# Docker – Install on docker01 – Runbook

This runbook describes how to set up a dedicated Ubuntu Server VM `docker01` on Proxmox and install Docker + Docker Compose.  
The VM is intended as a general-purpose container host (Traefik, monitoring stack, apps, etc.), not tied to a single app.

Example host: `docker01.example.lan`  
Example IP: `192.168.50.30/24`  
Gateway: `192.168.50.1`

> Replace hostnames and IP addresses with values that match your own network.

---

## 0. Prerequisites

You have:

- A Proxmox VE host (e.g. `pve01`) up and running.
- An Ubuntu Server ISO uploaded to Proxmox, for example:
  - `ubuntu-24.04-live-server-amd64.iso`
- A LAN, e.g. `192.168.50.0/24`.
- A free IP address for `docker01`, e.g. `192.168.50.30/24`.
- A DNS resolver in your network (router or separate DNS server).
- A planned Linux user on the VM (e.g. `admin` or `pandanett`) with sudo rights.

If you haven’t created the VM yet, use your Proxmox “create Ubuntu VM” runbook first, then come back here for the Docker part.

---

## 1. Create VM docker01 in Proxmox

In the Proxmox web GUI:

1. Click **Create VM**.
2. **General**:
   - **Node:** your Proxmox node (e.g. `pve01`)
   - **VM ID:** auto or a chosen number (e.g. `104`)
   - **Name:** `docker01`
3. **OS**:
   - **ISO image:** `ubuntu-24.04-live-server-amd64.iso`
   - **Guest OS:** `Linux`, kernel `6.x - 2.6` (or similar).
4. **System**:
   - **SCSI controller:** `VirtIO SCSI single`
   - **BIOS:** default (`SeaBIOS`) or UEFI – either is fine for Ubuntu.
   - **Qemu Agent:** enabled (recommended).
5. **Disks**:
   - **Bus/Device:** `SCSI`
   - **Storage:** `local-lvm` (or your VM storage)
   - **Disk size:** `40 GiB` (or more if you expect many containers).
6. **CPU**:
   - **Sockets:** `1`
   - **Cores:** `2` (can be increased later).
7. **Memory**:
   - `4096` MiB (4 GiB) as a starting point.
8. **Network**:
   - **Bridge:** `vmbr0`
   - **Model:** `VirtIO (paravirtualized)`

Finish the wizard, then start the VM and open **Console**.

---

## 2. Install Ubuntu Server on docker01

In the VM console:

1. Select language, keyboard, and locale as usual.
2. **Network**:
   - Use the main interface (e.g. `ens18`).
   - Set **static IPv4**:
     - Address: `192.168.50.30`
     - Netmask/prefix: `/24`
     - Gateway: `192.168.50.1`
     - DNS: your internal DNS resolver or router (e.g. `192.168.50.1`)
3. **Storage**:
   - Use entire disk.
   - Default LVM layout is fine.
4. **User**:
   - Full name: e.g. `admin`
   - Username: e.g. `admin`
   - Password: strong; store in KeePassXC.
5. Skip Ubuntu Pro if prompted (you can enable later if you want).
6. Ensure **OpenSSH server** is selected so you can SSH into the VM.
7. Let installation finish and reboot.

If the VM boots back into the ISO:

- Stop the VM.
- Remove the ISO from **Hardware → CD/DVD Drive**.
- Start the VM again.

---

## 3. Basic System Setup

Log in as your user (e.g. `admin`) via console or SSH:

```bash
ssh admin@192.168.50.30
```

### 3.1 Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

If a new kernel is installed, reboot:

```bash
sudo reboot
```

Then SSH back:

```bash
ssh admin@192.168.50.30
```

---

## 4. Install Docker and Docker Compose

On `docker01`:

### 4.1 Install Docker Engine from Ubuntu Repositories

For a homelab, the Ubuntu packages are usually sufficient and easy to maintain:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-plugin
```

### 4.2 Enable and Start the Docker Service

```bash
sudo systemctl enable --now docker
sudo systemctl status docker
```

`systemctl status` should show `active (running)`.

### 4.3 Allow Docker Commands Without sudo

Add your user (e.g. `admin`) to the `docker` group:

```bash
sudo usermod -aG docker $USER
```

Log out and back in, or run:

```bash
newgrp docker
```

Test:

```bash
docker ps
```

You should see the header line (`CONTAINER ID …`) and no “permission denied” errors.

Test the Docker Compose plugin:

```bash
docker compose version
```

---

## 5. Recommended SSH Hardening

Once Docker is working, apply basic SSH hardening (same pattern as on your other hosts):

1. Make sure your SSH public key (e.g. from `~/.ssh/id_ed25519.pub` on your client) is added to `~/.ssh/authorized_keys` for the user on `docker01` (e.g. `admin`).
2. Edit the SSH server config:

   ```bash
   sudo nano /etc/ssh/sshd_config
   ```

   Recommended minimum:

   ```text
   PermitRootLogin no
   PasswordAuthentication no
   ```

3. Restart SSH:

   ```bash
   sudo systemctl restart ssh
   ```

From now on, log in with:

```bash
ssh admin@docker01.example.lan
# or
ssh admin@192.168.50.30
```

using your SSH key.

---

## 6. Optional: Basic Directory Structure for Stacks

A simple convention for organizing Docker stacks:

```bash
mkdir -p ~/docker/{traefik,monitoring,apps}
```

Suggested use:

- `~/docker/traefik` – reverse proxy / ingress
- `~/docker/monitoring` – Prometheus, Grafana, exporters, log stack
- `~/docker/apps` – various application stacks (whoami, Gitea, etc.)

Each subfolder gets its own `docker-compose.yml`.

Example:

```bash
cd ~/docker/traefik
nano docker-compose.yml
# define your Traefik stack here
```

You can keep one `.env` per stack if needed.

---

## 7. Ready for Containers

At this point, `docker01` is a functional Docker host:

- Ubuntu Server installed and updated.
- Docker and `docker compose` working.
- SSH hardened and key-based login available.
- Basic directory structure ready for stacks.

Next typical steps (handled in separate runbooks):

- Set up Traefik with HTTP/HTTPS and ACME.
- Deploy monitoring stack (Prometheus + Grafana + exporters).
- Add apps like Gitea, Portainer, etc.