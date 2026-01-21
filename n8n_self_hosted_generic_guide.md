# Self‑Hosted n8n on VPS (Generic Guide)

This guide documents a **generic, privacy‑safe setup** for running **n8n** on a VPS using **Docker** and **Caddy**.
All provider‑specific, domain‑specific, and personal configuration details have been removed or replaced with placeholders.

Use this as a **public GitHub guide** or starting point for your own setup.

---

## Overview

**Stack**
- OS: Ubuntu (22.04+ recommended)
- Container runtime: Docker + Docker Compose
- Reverse proxy: Caddy (automatic HTTPS)
- Automation platform: n8n

**Goals**
- Secure by default
- Reproducible
- Easy to migrate
- Minimal public exposure

---

## Assumptions

- A VPS already exists
- Root or sudo access available
- A domain you control
- Basic Linux CLI familiarity

---

## 1. Connect to the VPS

```bash
ssh root@YOUR_SERVER_IP
```

---

## 2. System update

```bash
apt update && apt upgrade -y
```

Reboot if required:

```bash
reboot
```

---

## 3. Install Docker + Docker Compose

```bash
curl -fsSL https://get.docker.com | sh
```

Verify:

```bash
docker --version
docker compose version
```

---

## 4. Create service directory

```bash
mkdir -p /srv/n8n
cd /srv/n8n
```

**Why `/srv`:**
- Linux convention for long‑running services
- Easier backups and migrations

---

## 5. DNS configuration

Create an **A record** at your DNS provider:

| Type | Host | Value |
|----|----|----|
| A | n8n | YOUR_SERVER_IP |

Result:

```
n8n.your-domain.com → VPS IP
```

---

## 6. Install Caddy (Reverse Proxy)

```bash
apt install -y caddy
```

Check status:

```bash
systemctl status caddy --no-pager
```

---

## 7. Configure Caddy

Edit the Caddyfile:

```bash
nano /etc/caddy/Caddyfile
```

Example:

```caddy
n8n.your-domain.com {
    reverse_proxy localhost:5678
}
```

Reload Caddy:

```bash
systemctl reload caddy
```

Caddy will automatically:
- Obtain HTTPS certificates
- Renew them
- Proxy traffic securely

---

## 8. Create Docker Compose file

```bash
nano docker-compose.yml
```

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    ports:
      - "127.0.0.1:5678:5678"
    environment:
      - N8N_HOST=n8n.your-domain.com
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.your-domain.com/
      - NODE_ENV=production
      - GENERIC_TIMEZONE=UTC
      - N8N_PROXY_HOPS=1
    volumes:
      - n8n_data:/home/node/.n8n
      - /srv/n8n/python:/python

  python-runner:
    image: python:3.12-slim
    container_name: n8n-python-runner
    restart: unless-stopped
    command: sleep infinity
    volumes:
      - /srv/n8n/python:/python

volumes:
  n8n_data:
```

**Security notes**
- n8n is bound to localhost only
- Public traffic flows through Caddy
- Data persists via Docker volumes

---

## 9. Start services

```bash
docker compose up -d
```

Verify:

```bash
docker ps
```

---

## 10. Access n8n

Open:

```
https://n8n.your-domain.com
```

Complete initial owner setup.

After setup:
- `/setup` is disabled
- Authentication is required

---

## 11. Python runner (optional)

Verify container:

```bash
docker exec -it n8n-python-runner python --version
```

Test:

```bash
docker exec -it n8n-python-runner python -c "print('ok')"
```

### Recommended usage from n8n

Run Python scripts via:
- SSH node
- Execute Command node

Example:

```bash
docker exec -i n8n-python-runner python /python/script.py
```

---

## 12. Firewall (recommended)

```bash
apt install -y ufw
ufw allow 22
ufw allow 80
ufw allow 443
ufw enable
```

---

## 13. Backups

### n8n data volume

```bash
docker run --rm   -v n8n_n8n_data:/data   -v /srv:/backup   alpine   tar czf /backup/n8n_backup_$(date +%F).tar.gz /data
```

### Python scripts (optional)

```bash
tar czf /srv/python_scripts_backup_$(date +%F).tar.gz /srv/n8n/python
```

---

## 14. Updating n8n

```bash
cd /srv/n8n
docker compose pull
docker compose up -d
```

Verify version:

```bash
docker exec -it n8n n8n --version
```

---

## Notes

- Consider pinning a specific n8n image version for production
- Additional apps can be added via Caddy subdomains
- Migration = copy `/srv` + Docker volumes

---

End of guide.
