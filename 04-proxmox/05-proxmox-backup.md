# Proxmox – Backup Jobs – Runbook

This runbook describes how to set up regular backups of VMs and containers in Proxmox VE using built‑in VZDump backup jobs.

Applies to: any Proxmox VE node or cluster (e.g. `pve01.example.lan`).

---

## 0. Prerequisites

- Proxmox VE installed and accessible via web GUI.
- At least one storage defined that supports backups:
  - Type `Directory`, `NFS`, `CIFS`, `Proxmox Backup Server`, etc.
  - Sufficient free space for multiple backup snapshots.
- You can log in as an admin user (e.g. `admin@pve` or `root@pam`).

---

## 1. Decide Backup Storage and Strategy

Before creating jobs, decide:

- **Storage target**
  - Local disk on the node (e.g. `local` or `local-backup`)
  - Remote NAS via NFS/SMB
  - Proxmox Backup Server (PBS) if you use it
- **What to back up**
  - All VMs and containers
  - Only selected guests (e.g. critical services)
- **Schedule**
  - Daily at night (typical for homelab)
  - Weekly or additional ad‑hoc jobs if needed
- **Retention**
  - Example homelab strategy:
    - Keep last 7 daily backups
    - Optionally keep weekly/monthly on a different storage

---

## 2. Configure Backup Storage (Example: Directory Storage)

If you already have a backup storage configured, skip to section 3.

Example: create a dedicated backup directory on a local disk.

1. SSH or use node shell to create a directory, e.g.:

   ```bash
   mkdir -p /mnt/backup/proxmox
   ```

2. In the Proxmox web GUI:
   3. Click **Datacenter → Storage → Add → Directory**.
   4. Set:
      - **ID:** `backup-local` (example)
      - **Directory:** `/mnt/backup/proxmox`
      - **Content:** check **VZDump backup file** (you can uncheck other types if this is backup‑only)
      - **Nodes:** select the node(s) that can access this path
   5. Click **Add**.

You now have a storage named `backup-local` usable for backups.

---

## 3. Create a Scheduled Backup Job

Example: daily snapshot backup of all guests to `backup-local`.

1. In the Proxmox GUI, click **Datacenter**.
2. Go to **Datacenter → Backup**.
3. Click **Add**.
4. Set:
   - **Node:** select the Proxmox node (or `All` if appropriate)
   - **Storage:** `backup-local` (or your chosen backup storage)
   - **Schedule:** e.g. `daily` at `03:00`
   - **Selection mode:**
     - `All`  – back up all VMs/containers on the node
     - or `Include selected VMs` – pick specific ones
   - **Compression:** `ZSTD` (good balance of speed/size)
   - **Mode:** `Snapshot` (recommended for running guests)
   - **Send email to:** optional, if you want email reports
5. Under **Prune/Keep** (retention), configure for example:
   - `Keep last`: `7`
   - Leave weekly/monthly/yearly at `0` unless you want tiered retention.
6. Click **OK** / **Create**.

Proxmox will now run this backup job according to the schedule.

---

## 4. Run a Manual Test Backup

After creating the job:

1. Select the new job in **Datacenter → Backup**.
2. Click **Run now**.
3. Open the **Tasks** panel (lower right) and watch the backup job.
4. Confirm that the status is `OK` when finished.

To check the backup files:

1. Click the **node** in the left tree.
2. Go to **Storage → backup-local → Backups** (or your storage).
3. You should see entries like:
   - `vzdump-qemu-<vmid>-...`
   - `vzdump-lxc-<vmid>-...`

---

## 5. Verify Restore (Basic Check)

A backup is only useful if you can restore it. Basic verification steps:

1. Choose a small, non‑critical VM or test container.
2. Go to **Storage → backup-local → Backups**.
3. Select one of its backup entries.
4. Click **Restore**.
5. In the dialog:
   - Choose a different VMID or enable **Restore as** if you want to avoid overwriting.
   - Optionally restore to a different storage.
6. Start the restore and monitor the task.
7. Boot the restored VM/LXC and confirm it works.
8. Remove the test restore afterwards if you don’t need it.

---

## 6. Notes and Tips

- **Snapshot mode:** requires guests to have disks on storage that supports snapshots (e.g. LVM‑thin, ZFS). Proxmox will fall back to other modes if needed.
- **Running vs. stopped guests:**
  - `Snapshot` mode backs up running guests with minimal downtime.
  - `Stop` mode shuts down the guest during backup (safer but more intrusive).
- **Network backup targets:** when backing up to NFS/SMB, ensure:
  - Network is stable
  - Permissions allow Proxmox to read/write

For advanced setups (offsite backups, Proxmox Backup Server, encryption), use separate runbooks.

---

## 7. Related Runbooks / Next Steps

- `proxmox-install.md` – Install Proxmox VE
- `proxmox-users-admin-2fa.md` – Users, admin account and 2FA
- `proxmox-non-subscription-repo.md` – Switch to no-subscription APT repo
- `proxmox-create-vm-and-lxc.md` – Create VMs and containers
- `proxmox-backup-offsite.md` – (optional) Offsite / NAS / PBS backup strategy