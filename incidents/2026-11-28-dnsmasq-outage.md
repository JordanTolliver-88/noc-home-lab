# Incident Report: rpi4 unreachable after SW1 power cycle

| | |
|---|---|
| **Date** | 2026-11-28 |
| **Duration** | ~1h45m (approx. 13:50 – 15:37 EST) |
| **Severity** | Medium. One server down, and DNS/NTP lost for lab clients |
| **Affected** | `rpi4` (10.10.20.10), DHCP on VLAN 20/30, TFTP |
| **Root cause** | dnsmasq could not restart because of conflicting bind options in `/etc/dnsmasq.d/` |
| **Status** | Resolved |

## Environment

- **SW1**: Cisco Catalyst 2960, IOS 12.2(55)SE, mgmt `10.10.10.2`
- **Router / services host**: Ubuntu ThinkCenter, router-on-a-stick over USB NIC `enx6c6e0755838c` → SW1 `Gi0/1` (802.1Q trunk, native VLAN 999)
  - `vlan10` MGMT `10.10.10.1/24`
  - `vlan20` SERVERS `10.10.20.1/24`
  - `vlan30` USERS `10.10.30.1/24`
  - Services: dnsmasq (DHCP only, `port=0`), tftpd-hpa (`10.10.10.1:69`), LibreNMS
- **rpi4**: SW1 `Fa0/1`, VLAN 20, port-security (sticky MAC `98fe.5463.e885`), DHCP reservation `10.10.20.10`. Provides DNS and NTP to lab clients.

## Summary

SW1 was unplugged and plugged back in. When the trunk link dropped, the ThinkCenter's VLAN interfaces went down and dnsmasq and tftpd-hpa failed. tftpd-hpa came back with a plain restart. dnsmasq would not start, because two config files in `/etc/dnsmasq.d/` set options that can't be used together:

- `lab.conf` → `bind-dynamic`
- `ubuntu-fan` (installed by the `ubuntu-fan` package) → `bind-interfaces`

```
dnsmasq: cannot set --bind-interfaces and --bind-dynamic
```

dnsmasq had been running since before the conflict existed, so the problem stayed hidden until the service had to restart. With no DHCP server, rpi4 never got its address back.

## Timeline (EST)

| Time | Event |
|---|---|
| ~13:50 | SW1 power-cycled |
| 14:53 | `ping 10.10.20.10` → `Destination Host Unreachable` from `10.10.20.1` |
| 14:55 | SW1 checked: VLANs, trunk (10,20,30,999 allowed) and Fa0/1 (connected, VLAN 20) all correct. The config had survived the reboot. |
| 15:00 | Port-security checked on Fa0/1: `Secure-up`, 0 violations. Ruled out. `Last Source Address 0000.0000.0000` showed the Pi wasn't sending any traffic. |
| 15:14 | `systemctl list-units` showed **dnsmasq.service failed** and **tftpd-hpa.service failed** |
| 15:15 | tftpd-hpa restarted successfully |
| 15:16 | `systemctl restart dnsmasq` failed |
| 15:20 | Manual run showed `port 53: Address already in use` (a false lead, see below) |
| 15:34 | Ran dnsmasq the way the service does (`--conf-dir=/etc/dnsmasq.d`): `cannot set --bind-interfaces and --bind-dynamic`. **Root cause found.** |
| 15:35 | Commented out `bind-interfaces` in `/etc/dnsmasq.d/ubuntu-fan`. dnsmasq started. |
| 15:36 | `DHCPACK(vlan20) 10.10.20.10 98:fe:54:63:e8:85 rpi4`. **Resolved.** |

## Troubleshooting path

1. **Layer 2 on the switch.** `show vlan brief`, `show interfaces status`, `show interfaces trunk` and `show mac address-table vlan 20` were all correct. The ThinkCenter's MAC was learned on Gi0/1 in VLAN 20, so ARP requests were reaching the switch.
2. **Port-security.** No violations. The port was up, but no frames had come from the Pi since the reboot.
3. **Services on the router.** dnsmasq and tftpd-hpa were both in a failed state.
4. **Finding the real dnsmasq error.** `journalctl | tail` only showed systemd's generic "exit-code" message. Running dnsmasq in the foreground printed the actual error.

### False leads

- **Port 53 conflict with systemd-resolved.** Running `sudo dnsmasq --no-daemon` without `--conf-dir` skips `/etc/dnsmasq.d/lab.conf`, so DNS was left on (`port=0` was never read) and it collided with systemd-resolved. The service itself was never failing for this reason. **Lesson:** reproduce a service failure with the same arguments the service uses.
- **`bad option at line 1 of /etc/dnsmasq.conf`.** This was an accidental edit made while troubleshooting, and it was fixed right away. **Lesson:** run `dnsmasq --test --conf-dir=/etc/dnsmasq.d` after every config edit.

## Fix

```bash
sudo sed -i 's/^bind-interfaces/#bind-interfaces/' /etc/dnsmasq.d/ubuntu-fan
sudo systemctl restart dnsmasq
sudo systemctl restart tftpd-hpa
```

`bind-dynamic` was kept because it handles interfaces going down and coming back up without crashing dnsmasq.

## Lessons learned

- A service that's running fine can be hiding a broken config. It only shows up on restart.
- When a power cycle takes down an interface, services that bind to it can fail along with it.
- `systemctl` and `journalctl` summaries don't always show the real error. Run the daemon in the foreground with the same config it uses as a service.
- An access port can show "connected" while passing no traffic. Port-security's `Last Source Address` is a quick way to check whether the host is actually sending anything.

## Action items

- [ ] Add `Restart=on-failure` / `RestartSec=10` overrides for `dnsmasq` and `tftpd-hpa` (`sudo systemctl edit <service>`)
- [ ] Remove the `ubuntu-fan` package if FAN networking isn't used, so an update can't bring the `bind-interfaces` line back
- [ ] Keep `lab.conf` in this repo under version control
- [ ] Add LibreNMS service checks for dnsmasq and rpi4's DNS/NTP
- [ ] Test after each config change: `sudo dnsmasq --test --conf-dir=/etc/dnsmasq.d`
- [ ] Practice a planned SW1 reload and confirm every service recovers without manual work
