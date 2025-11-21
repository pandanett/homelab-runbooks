# Obsidian – Install and Set Up Vault – Runbook

This runbook describes how to install Obsidian on Windows and set up a local vault for your homelab documentation.

Example vault folder:
- `C:\Users\<user>\Documents\pandanett\`

Replace `<user>` with your actual Windows username.

---

## 0. Prerequisites

- Windows 10 or 11.
- Local admin rights on the machine.
- A folder where your Obsidian vault will live, for example:
  - `C:\Users\<user>\Documents\pandanett\`

---

## 1. Download and Install Obsidian

1. Open: https://obsidian.md
2. Click **Download**.
3. Choose **Windows** and download the installer (`Obsidian-Setup-<version>.exe`).
4. When the download is finished, open your **Downloads** folder.
5. Double-click the installer (`Obsidian-Setup-<version>.exe`).
6. If Windows asks whether to allow the app to make changes, click **Yes**.
7. Follow the installer (defaults are fine). Obsidian will start automatically after installation.

---

## 2. Create or Select Your Vault Folder

If you already have a folder for your notes (for example created manually or cloned from Git), you can use it directly.

1. Make sure the folder exists, e.g.:
   - `C:\Users\<user>\Documents\pandanett\`
2. If it doesn’t exist yet, create it in File Explorer.

---

## 3. Open the Folder as an Obsidian Vault

1. Start **Obsidian**.
2. On the start screen, choose **Open folder as vault**.
3. Browse to:
   - `C:\Users\<user>\Documents\pandanett\`
4. Click **Select folder** (or **Open**).

That folder is now your Obsidian vault.

---

## 4. Recommended Folder Structure Inside the Vault

You can adjust this later, but a simple starting structure:

- `01-Network/`
- `02-Servers/`
- `03-Services/`
- `99-Runbooks/`

(If you prefer Norwegian names, you can keep using `01-Nettverk`, `02-Servere`, etc.)

---

## 5. Create Initial Notes

Inside Obsidian, create some first files to anchor the structure:

1. In the vault root:
   - `00-Overview.md`  
     Short summary of your homelab: what exists, and where to find things.

2. Under **network** folder, e.g. `01-Network\`:
   - `IP-plan.md`  
     IP plan for LAN, management, servers, IoT, guest, etc.

3. Under **servers** folder, e.g. `02-Servers\`:
   - `pve01.md`  
     Proxmox hypervisor node documentation.

4. Under **services** folder, e.g. `03-Services\`:
   - `adguard01.md`  
     DNS / Ad blocker service documentation.

You can later add more notes such as:

- `docker01.md` (Docker host)
- `netbox01.md` (IPAM/CMDB)
- `tailscale01.md` (VPN / subnet router)
- `ucg-ultra01.md` (gateway/router)

---

## 6. Basic Obsidian Tips

- **Create a new note:**  
  `Ctrl + N` or click the **New note** icon.
- **Search notes:**  
  `Ctrl + O` or **Search** on the left sidebar.
- **Internal links:**  
  Type `[[` and start writing a note name to link to it, e.g. `[[pve01]]`.
- **Folders:**  
  Use the left **File explorer** pane to create and move folders/notes.

---

## 7. Related Runbooks

- `installer-keepassxc.md` – KeePassXC vault for passwords
- `proxmox-install.md` – Proxmox VE installation
- `proxmox-users-admin-2fa.md` – Proxmox admin users and 2FA