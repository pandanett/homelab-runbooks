# NetBox – Install with netbox-docker on netbox01 – Runbook

This runbook describes how to install and run NetBox using the official **netbox-docker** stack on a dedicated VM called `netbox01`.

Example host: `netbox01.example.lan`  
Example IP: `192.168.50.20`

> Replace hostnames and IP addresses with values that match your own environment.

---

## 0. Prerequisites

Before you start, you should have:

- A Proxmox VE host available.
- A dedicated VM for NetBox, for example:
  - Name: `netbox01`
  - OS: Ubuntu Server (e.g. 24.04 LTS)
  - IP: `192.168.50.20`
- On `netbox01`:
  - Docker and docker-compose (or `docker compose`) installed.
  - A non-root user with sudo (e.g. `admin` or `pandanett`).
  - SSH key-based login set up (optional but recommended).

If you don’t have the VM yet:

- Create it using your Proxmox VM runbook (e.g. `proxmox-create-ubuntu-vm.md`).
- Then install Docker using your Docker installer runbook (e.g. `installer-docker.md`).

---

## 1. Prepare Directory on netbox01

SSH into `netbox01` as your regular user (with sudo):

```bash
ssh admin@netbox01.example.lan
# or: ssh admin@192.168.50.20
```

Create and own the NetBox directory:

```bash
sudo mkdir -p /opt/netbox
sudo chown "$USER":"$USER" /opt/netbox
cd /opt/netbox
```

---

## 2. Clone netbox-docker (release Branch)

Inside `/opt/netbox`:

```bash
git clone --branch release https://github.com/netbox-community/netbox-docker.git .
```

Check contents:

```bash
ls
# docker-compose.yml, docker-compose.override.yml.example, env/, etc.
```

---

## 3. Create Local Override File

Create a local `docker-compose.override.yml` (you can edit it later if needed):

```bash
cp docker-compose.override.yml.example docker-compose.override.yml
```

The default setup is fine for a homelab:

- Postgres + Redis containers
- NetBox web container
- Basic volumes defined

You can later adjust volumes, ports, and environment variables in:

- `.env` and files in `env/`
- `docker-compose.override.yml`

---

## 4. Start NetBox with Docker Compose

From `/opt/netbox`:

```bash
cd /opt/netbox
docker-compose pull
docker-compose up -d
```

Check status:

```bash
docker-compose ps
```

You should see containers similar to:

- `netbox_netbox_1` – Up (healthy)
- `netbox_postgres_1` – Up (healthy)
- `netbox_redis_1` – Up (healthy)
- `netbox_redis-cache_1` – Up (healthy)

If anything is not healthy, check logs:

```bash
docker-compose logs -f
```

---

## 5. Create a NetBox Superuser

From `/opt/netbox`:

```bash
cd /opt/netbox
docker-compose exec netbox ./manage.py createsuperuser
```

Answer the prompts:

- Username: e.g. `netboxadmin`
- Email: your email
- Password: strong password you store in your password manager

This account will be used to log into the NetBox web UI.

---

## 6. Access NetBox Web UI

By default, NetBox listens on port `8080` inside the container and is mapped to port `8000` on the host in the standard netbox-docker setup.

From your LAN, open a browser and go to:

```text
http://netbox01.example.lan:8000/
# or
http://192.168.50.20:8000/
```

Log in using the superuser account you created in step 5.

Later, you can put NetBox behind a reverse proxy (e.g. Traefik or Nginx) and use HTTPS and a friendly URL such as:

```text
https://netbox.example.lan/
```

---

## 7. Basic Maintenance

All commands below assume you are on `netbox01` and in `/opt/netbox`.

### 7.1. View Logs

```bash
cd /opt/netbox
docker-compose logs -f netbox
```

### 7.2. Start / Stop / Restart

```bash
cd /opt/netbox

# Stop all NetBox containers
docker-compose stop

# Start all containers again
docker-compose start

# Bring everything down (stops and removes containers)
docker-compose down

# Recreate containers in the background
docker-compose up -d
```

### 7.3. Upgrade NetBox

To pull updates (on the `release` branch):

```bash
cd /opt/netbox
git pull
docker-compose pull
docker-compose up -d
```

For major upgrades, always check the official NetBox and netbox-docker release notes first for any breaking changes or required manual steps.

---

## 8. Backup Considerations

For a homelab, at minimum:

- Include `/opt/netbox` in your VM-level backups (Proxmox backup job).
- Consider periodic dumps of:
  - The Postgres database (if you need faster / granular restore).
  - Configuration files and any custom plugins.

Backup examples and restore procedures can be handled in a separate dedicated backup runbook.