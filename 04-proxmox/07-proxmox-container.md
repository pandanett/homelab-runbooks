# Proxmox – Create Ubuntu LXC Container – Runbook

This runbook describes how to create a new Ubuntu LXC container in Proxmox VE.  
Use it as a template for hosts like `adguard01`, `tailscale01`, or lightweight services.

Applies to: any Proxmox VE node or cluster (e.g. `pve01.example.lan`).

> Replace hostnames, CTIDs and IP addresses with your own values.

---

## 0. Prerequisites

- Proxmox VE installed and accessible via web GUI.
- You can log in as an admin user (e.g. `admin@pve` with 2FA).
- Network bridge exists for LAN (e.g. `vmbr0`).
- You know:
  - Desired container hostname, e.g. `ct01.example.lan`.
  - Planned IP address (static or DHCP), e.g. `192.168.1.60/24`, gateway `192.168.1.1`.

---

## 1. Download Ubuntu LXC Template

1. In the Proxmox web GUI, click the **node** (e.g. `pve01`) in the left tree.
2. Go to **Local (local) → CT Templates**.
3. Click **Templates**.
4. In the template list:
   - Search for `ubuntu`.
   - Choose a recent `ubuntu-XX.XX-standard_...` template (e.g. `ubuntu-24.04-standard_24.04-1_amd64.tar.zst`).
5. Select it and click **Download**.
6. Wait until the download finishes – the template should now appear under **CT Templates**.

---

## 2. Create the LXC Container (Wizard)

Example container: `ct01.example.lan` with CTID `200`.

1. In the top-right, click **Create CT**.
2. **General** tab:
   - **Node:** `pve01` (or whichever node you are using)
   - **CT ID:** e.g. `200`
   - **Hostname:** e.g. `ct01`
   - **Password:** set a strong root password (used for console login)
   - **Unprivileged container:** **checked** (recommended for security unless you have a reason to use privileged)
   - Click **Next**.
3. **Template** tab:
   - **Storage:** `local` (or wherever the template is stored)
   - **Template:** select your downloaded Ubuntu template (e.g. `ubuntu-24.04-standard_...`)
   - Click **Next**.
4. **Root disk** tab:
   - **Storage:** choose your main container storage (e.g. `local-lvm` or another directory storage)
   - **Disk size:** e.g. `8`–`16` GiB depending on use
   - Click **Next**.
5. **CPU** tab:
   - **Cores:** e.g. `1` or `2` (containers are lightweight; adjust as needed)
   - Click **Next**.
6. **Memory** tab:
   - **Memory (MiB):** e.g. `512`–`2048` depending on use
   - **Swap (MiB):** e.g. `512` or `1024`
   - Click **Next**.
7. **Network** tab:
   - **IPv4:** choose:
     - `DHCP` – if you want your router/DHCP to assign an IP, or
     - `Static` – to set a fixed IP:
       - IP address: e.g. `192.168.1.60/24`
       - Gateway: e.g. `192.168.1.1`
   - **Bridge:** `vmbr0` (or your LAN bridge)
   - **Firewall:** optional, can be left enabled
   - VLAN tag: leave empty unless you use VLANs
   - Click **Next**.
8. **DNS** tab:
   - Leave as default (use host settings), or set explicit DNS:
     - DNS server: e.g. your DNS resolver IP
     - Search domain: e.g. `example.lan`
   - Click **Next**.
9. **Confirm** tab:
   - Review the summary.
   - Check **Start after created** if you want it to boot immediately.
   - Click **Finish**.

The container is now created and will boot into Ubuntu.

---

## 3. First Login and Basic Setup Inside the Container

1. In the left tree, select the new container (e.g. `200 (ct01)`).
2. Click **Console**.
3. Log in as:
   - User: `root`
   - Password: the password you set in the wizard.
4. Update packages:

   ```bash
   apt update
   apt full-upgrade -y
   ```

5. (Optional) Set timezone:

   ```bash
   timedatectl set-timezone Europe/Oslo
   ```

6. Install basic tools (optional but useful):

   ```bash
   apt install -y sudo nano vim curl htop
   ```

If you want a non-root user inside the container:

```bash
adduser admin
usermod -aG sudo admin
```

---

## 4. Install OpenSSH Server in the Container (Optional but Common)

If you want to SSH directly into the container:

1. Inside the container, install SSH server:

   ```bash
   apt install -y openssh-server
   ```

2. Check that SSH is running:

   ```bash
   systemctl status ssh
   ```

3. Note the container’s IP (visible in Proxmox **Summary** or via `ip addr`).

You can now SSH into it from your client once keys are configured.

---

## 5. Add Your Public SSH Key to the Container

> This assumes you already generated an SSH key on your client machine.  
> If not, see `proxmox-create-ubuntu-vm.md` (section: *Generate an SSH Key on Your Client*).

1. On your client (laptop/desktop), show your public key:

   - **Windows (PowerShell)**:

     ```powershell
     type $env:USERPROFILE\.ssh\id_ed25519.pub
     ```

   - **Linux/macOS**:

     ```bash
     cat ~/.ssh/id_ed25519.pub
     ```

2. Copy the full line starting with `ssh-ed25519`.
3. Inside the container (console or SSH), as the user you want to log in as (e.g. `admin`):

   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys
   ```

4. Paste the public key into `authorized_keys`, save and exit.
5. Fix permissions:

   ```bash
   chmod 600 ~/.ssh/authorized_keys
   ```

6. Test SSH from your client:

   ```bash
   ssh admin@ct01.example.lan
   # or
   ssh admin@192.168.1.60
   ```

If it works, you have key-based SSH access to the container.

---

## 6. Optional: Basic SSH Hardening in the Container

1. Inside the container, edit SSH config:

   ```bash
   sudo nano /etc/ssh/sshd_config
   ```

2. Ensure or add:

   ```text
   PermitRootLogin no
   PasswordAuthentication no
   ```

3. Restart SSH:

   ```bash
   sudo systemctl restart ssh
   ```

Now only key-based login is allowed, and root login via SSH is disabled.

---

## 7. Usage Notes for LXC vs VM

- LXC containers share the Proxmox host kernel and are lighter than full VMs.
- Some low-level operations (custom kernels, certain Docker setups) may not work well in unprivileged LXC.
- For “appliance-like” workloads (DNS, small services, agents), LXC is usually ideal.
- For heavier or more complex workloads, use a full VM (see `proxmox-create-ubuntu-vm.md`).

---

## 8. Related Runbooks

- `proxmox-create-ubuntu-vm.md` – Create an Ubuntu VM (full virtual machine)
- `proxmox-install.md` – Install Proxmox VE
- `proxmox-users-admin-2fa.md` – Users, admin account and 2FA
- `proxmox-non-subscription-repo.md` – No-subscription APT repository
- `proxmox-backup-jobs.md` – Backup jobs for VMs and containers
- `proxmox-acme-loopia.md` – ACME / Let’s Encrypt certificates with Loopia DNS