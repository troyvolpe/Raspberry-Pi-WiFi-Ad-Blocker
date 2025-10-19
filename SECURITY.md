# SECURITY.md

Responsible disclosure
- If you discover a security vulnerability, please open a private issue titled `SECURITY:` and include reproducible steps, environment details, and a minimal proof-of-concept if possible.
- If you prefer private contact, provide an email address in this file (maintainer may add one).

Basic hardening recommendations
- Change default passwords immediately after first boot.
- Use SSH key authentication and disable password authentication in `/etc/ssh/sshd_config`:

```text
PasswordAuthentication no
```

- Keep system packages and Pi‑hole updated:

```bash
sudo apt update && sudo apt upgrade -y
sudo pihole -g
```

- Restrict Admin UI access to the LAN or expose it only via a VPN.
- Regularly backup `/etc/pihole` and `/etc/dnsmasq.d`.
