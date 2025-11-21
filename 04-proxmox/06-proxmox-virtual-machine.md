# Proxmox – Create Ubuntu VM – Runbook

This runbook describes how to create a new Ubuntu Server virtual machine (VM) in Proxmox VE.  
Use it as a template for hosts like `docker01`, `netbox01`, `dev01`, etc.

Applies to: any Proxmox VE node or cluster (e.g. `pve01.example.lan`).

> Replace hostnames, VMIDs and IP addresses with your own values.

---

## 0. Prerequisites

- Proxmox VE installed and accessible via web GUI.
- You can log in as an admin user (e.g. `admin@pve` with 2FA).
- You have an Ubuntu Server ISO downloaded (e.g. `ubuntu-24.04-live-server-amd64.iso`).

Optional but recommended:

- Planned hostname for the VM, e.g. `vm01.example.lan`.
- Planned IP address, e.g. `192.168.1.50/24`, gateway `192.168.1.1`.

---

## 1. Upload Ubuntu ISO to Proxmox

1. In the Proxmox web GUI, click the **node** (e.g. `pve01`) in the left tree.
2. Go to **Local (local) → ISO Images**.
3. Click **Upload**.
4. Select your Ubuntu Server ISO file.
5. Click **Upload** and wait until it finishes.

The ISO should now appear under **ISO Images** on `local`.

---

## 2. Create the VM (Proxmox Wizard)

Example VM: `vm01.example.lan` with VMID `110`.

1. In the top-right corner, click **Create VM**.
2. **General** tab:
   - **Node:** `pve01` (or whichever node you are using)
   - **VM ID:** e.g. `110`
   - **Name:** e.g. `vm01`
   - Click **Next**.
3. **OS** tab:
   - **ISO image:** choose the Ubuntu Server ISO you uploaded.
   - **Guest OS type:** `Linux`
   - **Version:** `5.x - 6.x - 2.6 Kernel` (or similar, depending on Proxmox version)
   - Click **Next**.
4. **System** tab:
   - **Graphic card:** `Default`
   - **BIOS:** `OVMF (UEFI)` or `SeaBIOS` (UEFI recommended if your environment supports it)
   - **Machine:** `q35` (default is fine)
   - **SCSI Controller:** `VirtIO SCSI` (or `VirtIO SCSI single`)
   - Check **Qemu Agent** (important for IP reporting and clean shutdown).
   - Click **Next**.
5. **Disks** tab:
   - **Bus / Device:** `SCSI`
   - **Storage:** choose your main VM storage (e.g. `local-lvm`)
   - **Disk size:** e.g. `32` GiB (or whatever you need)
   - **Discard:** enable if storage supports it (optional)
   - Click **Next**.
6. **CPU** tab:
   - **Sockets:** `1`
   - **Cores:** e.g. `2` (or more, depending on use)
   - **Type:** `x86-64-v2-AES` (or `host` if you prefer)
   - Click **Next**.
7. **Memory** tab:
   - **Memory (MiB):** e.g. `4096` (4 GiB) or whatever fits your use
   - Ballooning: optional (can be left enabled for homelab)
   - Click **Next**.
8. **Network** tab:
   - **Bridge:** `vmbr0` (or your main LAN bridge)
   - **Model:** `VirtIO (paravirtualized)`
   - VLAN tag: leave empty unless you use VLANs.
   - Click **Next**.
9. **Confirm** tab:
   - Review the summary.
   - Check **Start after created** if you want it to boot immediately.
   - Click **Finish**.

The VM is now created and ready to install Ubuntu.

---

## 3. Install Ubuntu Server Inside the VM

1. In the left tree, select the new VM (e.g. `110 (vm01)`).
2. Click **Console**.
3. Follow the Ubuntu installer:
   - Choose language and keyboard layout.
   - Set hostname, e.g. `vm01`.
   - Configure user account (e.g. `admin` or `pandanett`).
   - **Networking:**
     - Either use DHCP, or set a static IP:
       - Address: e.g. `192.168.1.50/24`
       - Gateway: e.g. `192.168.1.1`
       - DNS: your resolver (e.g. `192.168.1.10` or router IP)
   - Filesystem: use guided install with LVM unless you have special needs.
   - Select OpenSSH server if you want SSH access from the start.
4. Let the installation finish.
5. When prompted, reboot the VM.

---

## 4. Install QEMU Guest Agent in the VM

To make Proxmox aware of the VM’s IP and support clean shutdown:

1. Log in to the VM via console or SSH.
2. Install the agent:

   ```bash
   sudo apt update
   sudo apt install -y qemu-guest-agent
   ```

3. Enable and start it:

   ```bash
   sudo systemctl enable --now qemu-guest-agent
   ```

4. In the Proxmox GUI:
   - Select the VM → **Options**.
   - Ensure **Qemu Agent** is set to `Enabled` (it should match what you set in the wizard).

After a short time, Proxmox should show the VM’s IP address in the **Summary** panel.

---

## 5. Generate an SSH Key on Your Client (Once)

Do this **on your laptop/desktop**, not inside the VM.

### 5.1. On Windows (PowerShell)

1. Open **PowerShell** on your Windows machine.
2. Run:

   ```powershell
   ssh-keygen -t ed25519 -C "homelab-key"
   ```

3. When asked for file location, press **Enter** to accept the default:

   ```text
   C:\Users\<your-user>\.ssh\id_ed25519
   ```

4. When asked for passphrase:
   - Either type a passphrase (recommended) or
   - Press **Enter** twice for no passphrase.

This creates:

- Private key: `C:\Users\<your-user>\.ssh\id_ed25519`
- Public key:  `C:\Users\<your-user>\.ssh\id_ed25519.pub`

5. View the public key so you can copy it:

   ```powershell
   type $env:USERPROFILE\.ssh\id_ed25519.pub
   ```

Copy the entire line that starts with `ssh-ed25519`.

> You only ever paste the **public** key (`id_ed25519.pub`) into servers.  
> Keep the **private** key (`id_ed25519`) secret.

### 5.2. On Linux/macOS (optional)

On a Linux or macOS client, run:

```bash
ssh-keygen -t ed25519 -C "homelab-key"
cat ~/.ssh/id_ed25519.pub
```

Copy the output line (the public key).

---

## 6. Add Your Public Key to the VM and Harden SSH

Do this **inside the VM** you just created.

1. Log in to the VM via console with the user you created during install, e.g. `admin`.
2. Create `.ssh` folder and set permissions:

   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   ```

3. Edit `authorized_keys`:

   ```bash
   nano ~/.ssh/authorized_keys
   ```

4. Paste the **public key** you copied from your client (the `ssh-ed25519 ...` line).
5. Save and exit, then fix permissions:

   ```bash
   chmod 600 ~/.ssh/authorized_keys
   ```

6. (Optional but recommended) Harden SSH:

   ```bash
   sudo nano /etc/ssh/sshd_config
   ```

   Ensure these lines are present:

   ```text
   PermitRootLogin no
   PasswordAuthentication no
   ```

7. Restart SSH:

   ```bash
   sudo systemctl restart ssh
   ```

8. Test from your client:

   ```bash
   ssh admin@vm01.example.lan
   # or
   ssh admin@192.168.1.50
   ```

You should log in without a password prompt (or with passphrase if you set one).

---

## 7. Clone Pattern for Additional VMs

For multiple similar VMs (e.g. `docker01`, `netbox01`, `dev01`):

1. Prepare one “golden” VM with:
   - Updated OS
   - QEMU Guest Agent
   - SSH key login configured
   - SSH hardening
2. Shut it down.
3. Right-click the VM in Proxmox → **Convert to template**.
4. Use **Create VM → Clone from template** (linked or full clone) to create new VMs.
5. After first boot of each clone:
   - Change hostname
   - Adjust static IP (if not using DHCP)
   - Update any app-specific config

---

## 8. Related Runbooks

- `proxmox-install.md` – Install Proxmox VE
- `proxmox-users-admin-2fa.md` – Users, admin account and 2FA
- `proxmox-non-subscription-repo.md` – No-subscription APT repository
- `proxmox-backup-jobs.md` – Backup jobs for VMs and containers
- `proxmox-acme-loopia.md` – ACME / Let’s Encrypt certificates with Loopia DNS