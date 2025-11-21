# Install Proxmox VE – Runbook

This runbook describes how to install Proxmox VE on a physical machine (for example a mini PC) and do basic post-install steps.

Intended example host: `pve01.example.lan`

---

## 0. Prerequisites and Warnings

- **The target disk will be wiped.** All data on the disk where Proxmox is installed will be erased.
- You have:
  - 1 × USB stick (at least 4 GB)
  - 1 × PC/laptop that can create a bootable USB (Windows)
  - Screen + keyboard connected to the server during installation
- Network:
  - Wired network connection to your main router
  - Planned IP for the Proxmox host, e.g. `192.168.1.2/24`

---

## 1. Download the Proxmox VE ISO

1. Go to: <https://www.proxmox.com/en/downloads>
2. Under **Proxmox Virtual Environment**, download:
   - **Proxmox VE ISO Installer** (latest stable version, e.g. 8.x)
3. Save the ISO file somewhere you can find it again, e.g.:  
   `C:\Users\<your-user>\Downloads\proxmox-ve_8.x.iso`

---

## 2. Create a Bootable USB with Rufus

1. Download Rufus from: <https://rufus.ie>
2. Insert the USB stick into the Windows PC (it will be erased).
3. Start `rufus.exe`.

In Rufus:

1. **Device:** select your USB stick.
2. **Boot selection:** click **SELECT** → choose the Proxmox ISO file.
3. **Partition scheme:**
   - Usually `GPT` (for UEFI systems).
4. **Target system:** `UEFI (non-CSM)` if available.
5. **File system:** `FAT32` (default is fine).
6. Click **START**.
7. Confirm that you want to erase everything on the USB stick.
8. Wait until Rufus finishes → close Rufus.

You now have a bootable Proxmox USB stick.

---

## 3. Boot the Server from USB

1. Plug the USB stick into the server.
2. Connect screen, keyboard and network cable.
3. Power on the server and enter the **boot menu / BIOS**:
   - Typically by pressing `F2`, `F12`, `DEL` or `ESC` right after powering on (watch the screen).
4. Choose the USB device as the boot source.
5. You should now see the Proxmox VE installer boot menu.

---

## 4. Install Proxmox VE

When the Proxmox boot menu appears:

1. Select **Install Proxmox VE (Graphical)**.
2. Accept the license (EULA).
3. **Target hard disk:**
   - Select the internal disk you want to use for Proxmox (this disk will be wiped).
   - Optionally click **Options** if you want to change the filesystem.
     - For a homelab, the default (e.g. `ext4`) is usually fine.
4. **Location / Time zone / Keyboard layout:**
   - Country / region: set your country.
   - Time zone: set your local time zone.
   - Keyboard: choose your preferred layout.
5. **Administrator password and email:**
   - Password: strong password for the `root` user.
   - Confirm password.
   - Email: an address you read (used for notifications).
6. **Management network configuration:**
   - Hostname: e.g. `pve01.example.lan`
   - IP address: e.g. `192.168.1.2`
   - Netmask: `255.255.255.0` (`/24`)
   - Gateway: e.g. `192.168.1.1`
   - DNS server:
     - Can be set to your router IP (e.g. `192.168.1.1`) or another resolver; you can change it later.

7. Review the summary and confirm the installation.

The installer will now:

- Partition the disk  
- Install Proxmox VE  
- Ask you to remove the USB stick and reboot when finished

---

## 5. First Boot and Web-GUI Login

After reboot:

1. The server boots from the Proxmox disk (USB removed).
2. When you see the login prompt on the console, note the IP address shown, e.g.:
   - `https://192.168.1.2:8006`
3. On another PC on the same network:

   - Open a web browser.
   - Go to:  
     `https://192.168.1.2:8006`  
     or, if local DNS is set up:  
     `https://pve01.example.lan:8006`

4. The browser will warn about a self-signed certificate – accept the warning / add an exception.
5. Log in with:
   - User: `root`
   - Password: the password you set during installation
   - Realm: `Linux PAM` (default)

Now the Proxmox web GUI is running and accessible.

---

## 6. Basic Post-Install

### 6.1. Update Proxmox via Shell

1. In the web GUI: select the node → **Shell**,  
   or SSH to `root@<PROXMOX-IP>`.

2. Run:

   ```bash
   apt update
   apt full-upgrade
   
