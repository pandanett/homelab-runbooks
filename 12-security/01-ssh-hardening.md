# SSH Hardening for Homelab Linux Hosts – Runbook

This runbook describes a simple, repeatable way to harden SSH on your homelab servers:

- Log in **only with SSH keys** (no passwords)
- Disable direct root logins over SSH
- Reduce brute‑force and password‑guessing attack surface

The pattern is:

1. Generate an SSH key on your client machine (for example, a Windows laptop)
2. Copy the **public** key to each Linux server
3. Disable password authentication in `sshd_config`
4. Repeat for every host in your homelab

---

## 0. Prerequisites

You have:

- A client machine (example: Windows 10/11 laptop)
- One or more Linux servers (Ubuntu/Debian/…)
- SSH access with a username and password for the first login

---

## 1. Generate an SSH key on the client (Windows example)

On your **Windows** laptop:

1. Open **PowerShell**.
2. Generate an Ed25519 key pair:

   ```powershell
   ssh-keygen -t ed25519 -C "homelab-laptop"
   ```

   Press Enter to accept the default file name and location, or specify a path if you prefer.

By default, keys are stored as:

- Private key: `C:\Users\<username>\.ssh\id_ed25519`
- Public key: `C:\Users\<username>\.ssh\id_ed25519.pub`

> **Important:**  
> Never share the private key (`id_ed25519`).  
> Only the public key (`id_ed25519.pub`) is copied to servers.

To display the public key again later:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub
```

Copy the entire line that starts with `ssh-ed25519` and ends with your comment (e.g. `homelab-laptop`).  
You will paste this into `authorized_keys` on each server.

---

## 2. Add your public key to a Linux server

Do this for each server you want to harden.

### 2.1 First login with password

From your client (PowerShell):

```powershell
ssh user@server.example.lan
```

Replace:

- `user` with the username on the server (e.g. `admin`, `ubuntu`, etc.)
- `server.example.lan` with the server’s hostname or IP address

Log in using the **password** for that user (this is the last time you should need it).

### 2.2 Create .ssh and authorized_keys

On the server:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh

nano ~/.ssh/authorized_keys
# paste the full ssh-ed25519 line from id_ed25519.pub, then save and exit

chmod 600 ~/.ssh/authorized_keys
```

Now test from the client in a **new** PowerShell window:

```powershell
ssh user@server.example.lan
```

If you can log in **without being asked for a password**, key‑based login is working.

---

## 3. Disable password logins on the server (sshd_config)

Once key login works, lock down SSH so only keys are accepted.

On the server:

```bash
sudo nano /etc/ssh/sshd_config
```

Ensure these lines exist (add or modify as needed):

```text
PasswordAuthentication no
PermitRootLogin no
```

Explanation:

- `PasswordAuthentication no`  
  → SSH will **not** accept passwords anymore (only keys).

- `PermitRootLogin no`  
  → Root cannot log in directly via SSH.  
    Instead, log in as a regular user (e.g. `user`) and use `sudo` to become root.

> If you really need root to log in with keys only, you can use:
>
> ```text
> PermitRootLogin prohibit-password
> ```
>
> This allows root logins with keys, but never with a password.  
> For most homelabs, disabling direct root logins (`PermitRootLogin no`) and using `sudo` is simpler and safer.

Save the file and restart the SSH service:

```bash
sudo systemctl restart ssh
```

Now test from the client:

```powershell
ssh user@server.example.lan
```

- Login should work **without a password**.
- If you try to log in with a user that has no key installed, it should now fail.

---

## 4. Repeat for all servers

Repeat sections **2** and **3** for each server in your homelab:

1. Log in with password the first time:

   ```powershell
   ssh user@another-server.example.lan
   ```

2. Create `~/.ssh/authorized_keys` and paste in the same public key:

   ```bash
   mkdir -p ~/.ssh
   chmod 700 ~/.ssh
   nano ~/.ssh/authorized_keys   # paste the ssh-ed25519 line
   chmod 600 ~/.ssh/authorized_keys
   ```

3. Test key login from the client.
4. Edit `/etc/ssh/sshd_config`:

   ```text
   PasswordAuthentication no
   PermitRootLogin no
   ```

5. Restart SSH:

   ```bash
   sudo systemctl restart ssh
   ```

Once this is done on all important nodes, SSH access to your homelab is:

- Key‑only (no passwords accepted)
- Without direct root logins (unless explicitly allowed with `prohibit-password`)
- Much harder to brute‑force or guess

Keep your private key safe and backed up—anyone who gets it (and its passphrase, if you set one) has the same SSH access you do.