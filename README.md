Example configuration values (DO NOT COMMIT)
- Hostname (example): example-host.local
- SSH user (example): pi_user
- Example password (replace immediately): <STRONG_PASSWORD>
- Wi‑Fi SSID (example): Your_SSID
- Wi‑Fi password (example): <WiFi_Password>
Replace the above placeholders with secure, private values. Do not publish real credentials or hostnames in the repository.
# Raspberry Pi Wi‑Fi Ad Blocker

A compact, low-power Raspberry Pi appliance that provides network-wide ad and tracker blocking using Pi‑hole. This project documents how to install, configure, and maintain a Pi‑hole instance on a Raspberry Pi Zero 2 W (or other supported Pi models) running Raspberry Pi OS Lite (64-bit).

Status: Stable for home use (manual install). Replace example values in these docs with your own secure credentials and hostnames.

## Features
- Network-wide DNS blocking using Pi‑hole (gravity lists)
- Small, low-power hardware (Raspberry Pi Zero 2 W recommended)
- Easy installation via the official Pi‑hole installer
- Manage blocklists, regex filters, and whitelists using the Pi‑hole Admin UI
- Works with most home routers; includes guidance for gateways that restrict DNS (e.g., some ISP gateways)

## Supported hardware & OS
- Raspberry Pi Zero 2 W (recommended)
- Raspberry Pi 3 / 4 also supported
- Raspberry Pi OS Lite (64-bit). Tested on Bullseye/Bookworm variants — verify your image version.

## Quick start (5–10 minutes)
1. Flash Raspberry Pi OS Lite (64-bit) to a MicroSD card using Raspberry Pi Imager.
2. Enable SSH and preconfigure Wi‑Fi/hostname in the Imager or by creating `ssh` and `wpa_supplicant.conf` on the boot partition.
3. Boot the Pi, SSH into it, and run the Pi‑hole installer:

```bash
curl -sSL https://install.pi-hole.net | bash
```

4. Follow the installer prompts. Recommended options:
   - Interface: `wlan0` (when using Wi‑Fi)
   - Upstream DNS: Cloudflare (1.1.1.1) or another privacy-respecting provider
   - Enable query logging if you want to see blocked/allowed queries

5. Reserve (pin) the Pi’s DHCP lease in your router or configure a static IP.
6. Point your router’s DNS to the Pi’s IP address to protect all LAN clients.
7. Visit the Admin UI at `http://<PI_IP_ADDRESS>/admin` and set a secure admin password:

```bash
sudo pihole -a -p
```

## What you’ll find in this repository
- `INSTALL.md` — step-by-step, copy‑paste friendly install and setup commands
- `CONTRIBUTING.md` — how to contribute, file issues, and submit PRs
- `SECURITY.md` — how to report security issues and basic hardening recommendations
- `CHANGELOG.md` — template for release notes and changes

## How it works (high level)
- Devices on your network ask DNS questions for domain names.
- Pi‑hole answers DNS queries and blocks known ad/tracker domains using gravity blocklists (or returns a null IP/NXDOMAIN).
- Blocked resources are not loaded by clients, reducing ads, trackers, and telemetry.

## Administration & common commands
- Tail real-time queries:

```bash
pihole -t
```

- Update blocklists (gravity):

```bash
sudo pihole -g
```

- Change the web admin password:

```bash
sudo pihole -a -p
```

- Check FTL service status:

```bash
sudo systemctl status pihole-FTL
```

## Backup & restore
- Use the Admin UI Teleporter (Admin → Teleporter) to export/import settings.
- CLI backup example:

```bash
sudo tar czf ~/pihole-backup-$(date +%F).tar.gz /etc/pihole /etc/dnsmasq.d
```

## Troubleshooting (common issues)
- No queries visible in Admin UI:
  - Verify the Pi’s IP: `hostname -I` or `ip addr`
  - Confirm router DHCP DNS is set to the Pi
  - Check `sudo systemctl status pihole-FTL`
  - Tail logs: `pihole -t`
- DNS resolution broken:
  - From a client: `dig @<PI_IP> example.com`
  - Ensure the Pi is reachable: `ping <PI_IP>`
- ISP gateway (e.g., Xfinity) forcing DNS:
  - On some gateways you must remove forced DNS entries and add your Pi as the DNS server for the Wi‑Fi network or DHCP scope. See `INSTALL.md` for guidance.

## Security & best practices
- Change default system and Pi‑hole passwords immediately.
- Prefer SSH keys and disable password login in `/etc/ssh/sshd_config` (`PasswordAuthentication no`).
- Keep the OS and Pi‑hole updated:

```bash
sudo apt update && sudo apt upgrade -y
sudo pihole -g
```

- Limit Admin UI exposure to the LAN, or expose it only over a VPN.

## Uninstall / Reset
- Uninstall Pi‑hole:

```bash
sudo pihole uninstall
```

- Revert router DNS to ISP defaults or public DNS to restore normal DNS behavior for clients.

## License
Choose a license and add a `LICENSE` file. If you’d like, tell me the preferred license and I will add it.

## Credits
- Pi‑hole — https://pi-hole.net
- StevenBlack blocklists — optional during installation

---
For full, step-by-step install commands see `INSTALL.md`.
