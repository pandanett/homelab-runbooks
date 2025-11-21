# Tailscale Subnet Router – Install on tailscale01 – Runbook

This runbook describes how to set up a small Ubuntu VM on Proxmox that runs Tailscale and advertises your home LAN as a subnet route.

Example:

- Proxmox host: `pve01`
- LAN subnet: `192.168.50.0/24`
- Gateway: `192.168.50.1`
- Tailscale VM: `tailscale01`
- Tailscale VM IP: `192.168.50.20/24`

> Replace hostnames and IP addresses with values that match your own network.

---

## 0. Prerequisites

You have:

- A Proxmox VE node (e.g. `pve01`) up and running.
- A functioning LAN (e.g. `192.168.50.0/24`).
- A free IP address for `tailscale01`, e.g. `192.168.50.20`.
- An Ubuntu Server ISO uploaded to Proxmox, e.g.:
  - `ubuntu-24.04-live-server-amd64.iso`
- A Tailscale account (e.g. login via GitHub, Google, etc.).

---

## 1. Create VM tailscale01 on Proxmox

In the Proxmox web GUI:

1. Click **Create VM**.
2. **General**:
   - **Name:** `tailscale01`
3. **OS**:
   - **ISO image:** `ubuntu-24.04-live-server-amd64.iso`
   - **Guest OS type:** `Linux`
4. **System**:
   - **Machine:** `q35` or default (either is fine)
   - **BIOS:** `OVMF (UEFI)` or `SeaBIOS` (default is fine)
   - **SCSI Controller:** `VirtIO SCSI single`
   - Check **Qemu Agent**.
5. **Disks**:
   - **Bus/Device:** `SCSI`
   - **Storage:** `local-lvm` (or your VM storage)
   - **Disk size:** `20 GiB`
   - **IO thread:** enabled (optional but recommended)
6. **CPU**:
   - **Sockets:** `1`
   - **Cores:** `1–2`
7. **Memory**:
   - `512–1024` MB RAM (enough for Tailscale).
8. **Network**:
   - **Bridge:** `vmbr0`
   - **Model:** `VirtIO (paravirtualized)`

Finish the wizard, then start the VM and open **Console**.

---

## 2. Install Ubuntu Server on tailscale01

In the VM console:

1. Select **Install Ubuntu Server**.
2. **Network**:
   - Interface: typically `ens18`.
   - IPv4 method: **Manual**.
   - Set:
     - **Address:** `192.168.50.20`
     - **Netmask / Prefix:** `255.255.255.0` (or `/24`)
     - **Gateway:** `192.168.50.1`
   - DNS:
     - Primary: your router or DNS resolver (e.g. `192.168.50.1`)
     - Optional secondary: `1.1.1.1` or similar.
3. **Storage**:
   - Use entire disk.
   - Default LVM layout is fine.
4. **Profile**:
   - Name: e.g. `admin`
   - Server name (hostname): `tailscale01`
   - Username: e.g. `admin`
   - Password: strong, store in password manager.
5. **SSH**:
   - Tick **Install OpenSSH server**.
6. Let the installer finish, then **Reboot**.

If the VM boots the ISO again after reboot:

- Stop the VM.
- Remove the ISO from **Hardware → CD/DVD Drive**.
- Start the VM again.

---

## 3. Basic Post-Install Setup

Log in to `tailscale01` via console or SSH:

```bash
ssh admin@192.168.50.20
```

Update the system:

```bash
sudo apt update && sudo apt upgrade -y
```

Optional useful tools:

```bash
sudo apt install -y vim htop curl
```

---

## 4. Install Tailscale

Run the official Tailscale install script:

```bash
curl -fsSL https://tailscale.com/install.sh | sudo bash
```

Then bring Tailscale up for the first time:

```bash
sudo tailscale up
```

The output will show a URL like:

```text
To authenticate, visit:

    https://login.tailscale.com/a/XXXXX
```

1. Open that URL in your browser.
2. Log in with your Tailscale account (e.g. GitHub).
3. Approve the new machine.

After this, `tailscale01` will appear in the Tailscale admin console under **Machines**.

---

## 5. Enable Subnet Routing for 192.168.50.0/24

### 5.1 Enable IP Forwarding

On `tailscale01`:

```bash
# Permanently enable IPv4 and IPv6 forwarding
echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding=1' | sudo tee -a /etc/sysctl.conf

# Apply immediately
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1

# Verify
sysctl net.ipv4.ip_forward
sysctl net.ipv6.conf.all.forwarding
# Both should return ... = 1
```

### 5.2 Start Tailscale with Subnet Route

Restart Tailscale with the subnet route advertised:

```bash
sudo tailscale up --reset --advertise-routes=192.168.50.0/24
```

If you see a warning like “UDP GRO forwarding is suboptimally configured”, it can usually be ignored in a homelab.

### 5.3 Approve the Route in Tailscale Admin

In the Tailscale admin web UI:

1. Go to **Machines**.
2. Click on `tailscale01`.
3. Under **Subnets**, approve/enable the route:
   - `192.168.50.0/24`

Once it shows as **Approved**, the subnet router is active.

---

## 6. Client Setup and Testing

### 6.1 Install Tailscale Client on Devices

On laptops/phones:

- Install the Tailscale app.
- Log in with the same Tailscale account.

### 6.2 Test Access to the Home LAN

From a client that is only on Tailscale (e.g. 4G, guest Wi-Fi):

- Ping the router:

  ```bash
  ping 192.168.50.1
  ```

- Open Proxmox (example):

  ```text
  https://192.168.50.2:8006
  ```

- Test other services in the LAN (`192.168.50.x`):
  - DNS/Ad blocker
  - Docker host
  - NetBox, etc.

If these work while the client is remote, the subnet router is functioning.

---

## 7. Optional: Exit Node (Route All Internet Traffic via Home)

If you also want `tailscale01` to be an **exit node**:

1. On `tailscale01`:

   ```bash
   sudo tailscale up --reset      --advertise-routes=192.168.50.0/24      --advertise-exit-node
   ```

2. In the Tailscale admin UI:
   - Approve `tailscale01` as an exit node.

3. On a client:
   - In the Tailscale app, choose **Use exit node** → select `tailscale01`.

Then all internet traffic from that client will go via your home network.  
If you only want LAN access, **do not enable** exit node; keep only the subnet route.

---

## 8. Useful Commands on tailscale01

```bash
# Show Tailscale status
sudo tailscale status

# Show Tailscale IPs
tailscale ip -4
tailscale ip -6

# Stop Tailscale daemon
sudo systemctl stop tailscaled

# Start Tailscale daemon
sudo systemctl start tailscaled

# Log this machine out of the tailnet
sudo tailscale logout