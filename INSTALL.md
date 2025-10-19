# INSTALL.md

This file contains explicit, copy-paste friendly steps to install and configure Pi‑hole on a Raspberry Pi (Zero 2 W recommended) using Raspberry Pi OS Lite (64-bit). Replace example values with your own.

Prerequisites
- Raspberry Pi Zero 2 W (or Pi 3/4)
- MicroSD card (≥ 16 GB recommended; you used 64 GB)
- Another computer to flash the image
- Wi‑Fi credentials (or Ethernet for a different model)

1) Flash Raspberry Pi OS Lite (64-bit)
- Download Raspberry Pi Imager: https://www.raspberrypi.com/software/
- Select OS → Raspberry Pi OS Lite (64-bit)
- Optionally, open Imager advanced settings (gear icon) and set:
  - Hostname (example): `example-host.local`
  - Enable SSH
  - Username and password (use a strong password)
  - Configure WLAN (SSID + passphrase)
  - Locale/timezone
- Write the image to the MicroSD and eject when done.

Manual preconfiguration (if you don’t use the Imager GUI)
- On the `boot` partition create an empty file named `ssh` to enable SSH on first boot.
- Create `wpa_supplicant.conf` with your Wi‑Fi credentials and country code. Example:

```conf
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
  ssid="Your_SSID"
  psk="Your_wifi_password"
}
```

2) Boot and SSH
- Insert the MicroSD into the Pi and power it up.
- SSH into the Pi (use hostname or IP):

```bash
ssh <user>@<hostname-or-ip>
# example
ssh pi_user@example-host.local
```

3) Run Pi‑hole installer
- On the Pi, run:

```bash
curl -sSL https://install.pi-hole.net | bash
```

- Installer decisions (recommended):
  - Interface: `wlan0` (if using Wi‑Fi)
  - Static IP: either configure it during install or reserve/pin via your router DHCP
  - Upstream DNS: Cloudflare (1.1.1.1 / 1.0.0.1) or another trusted provider
  - Blocklists: enable StevenBlack list and add others as needed
  - Query logging: enable if desired

4) Reserve the Pi’s IP in your router
- Find the Pi in your router’s DHCP clients and reserve (pin) its IP so it remains consistent.

5) Admin UI
- Visit: `http://<PI_IP_ADDRESS>/admin` (or `http://example-host.local/admin` if mDNS resolves)
- Set/change the admin password:

```bash
sudo pihole -a -p
```

6) Point clients to Pi for DNS
- Preferred: set your router DHCP scope to hand out the Pi’s IP as the DNS server.
- Alternate: set DNS on individual clients to the Pi IP.

7) Add lists and filters
- Admin UI → Lists → Add blocklists
- Admin UI → Domains → Add regex filters
- Update gravity after edits:

```bash
sudo pihole -g
```

8) Useful commands
- Tail logs: `pihole -t`
- Status: `pihole status`
- Update gravity: `sudo pihole -g`
- Uninstall: `sudo pihole uninstall`

Troubleshooting notes
- If your ISP gateway refuses custom DNS (e.g., Xfinity), see the router DNS / Xfinity guidance in `README.md`.
- Confirm interface names with `ip a` (some images use `eth0`, `wlan0`, or different names).

Security reminder
- Do not commit passwords or private keys. Replace the example credentials used in these docs.
