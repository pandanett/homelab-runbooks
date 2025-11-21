# Git + GitHub Setup for Homelab Vault – Runbook

This runbook describes how to:

- Install Git for Windows
- Initialize a Git repository for your Obsidian / homelab vault
- Push it to a **private** GitHub repository
- Use Git for daily sync and for setting things up on a new PC

The examples assume:

- Vault folder: `C:\Users\<username>\Documents\homelab-vault`
- GitHub repo: `yourgithubusername/homelab` (private)

> Replace usernames, paths, and emails with values that match your environment.

---

## 0. Prerequisites

You have:

- A Windows 10 or 11 PC
- An Obsidian (or plain Markdown) vault folder, for example:  
  `C:\Users\<username>\Documents\homelab-vault`
- A GitHub account (e.g. `yourgithubusername`)

---

## 1. Install Git for Windows (first time on a new PC)

1. Download **Git for Windows** from:  
   https://git-scm.com

2. Run the installer and use these recommended options for a typical setup (only the important ones listed):

   - **Editor:**  
     Choose **Notepad** or **Visual Studio Code** (avoid Vim if you are not used to it).

   - **Initial branch name:**  
     Select **Override the default branch name for new repositories**, set it to `main`.

   - **PATH environment:**  
     Choose **Git from the command line and also from 3rd-party software**.

   - **SSH executable:**  
     Choose **Use bundled OpenSSH**.

   - **HTTPS backend:**  
     Choose **Use the native Windows Secure Channel library**.

   - **Line endings:**  
     Choose **Checkout Windows-style, commit Unix-style line endings**.

   - **Terminal emulator:**  
     Choose **Use MinTTY (the default terminal of MSYS2)**.

   - **git pull behavior:**  
     Choose **Fast-forward or merge**.

   - **Credential helper:**  
     Choose **Git Credential Manager**.

   - **Extra options:**  
     Only **Enable file system caching** needs to be enabled.

3. Set your global identity (one time per machine):

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```

---

## 2. Initialize a Git repo in the vault folder (first time only)

Do this only once when the vault folder is new or not yet a Git repo.

1. Open File Explorer and go to your vault folder, for example:  
   `C:\Users\<username>\Documents\homelab-vault`

2. Right‑click inside the folder and choose **Git Bash Here**.

3. Initialize the repository and create a basic `.gitignore`:

   ```bash
   git init
   echo ".obsidian/" >> .gitignore
   echo ".DS_Store" >> .gitignore
   echo "thumbs.db" >> .gitignore
   ```

   Adjust `.gitignore` if you have other files/folders you don’t want in Git.

4. Make the first commit:

   ```bash
   git add .
   git commit -m "Initial homelab vault"
   ```

5. Check status:

   ```bash
   git status
   # Expected: "nothing to commit, working tree clean"
   ```

---

## 3. Create a private GitHub repository (first time overall)

1. Go to https://github.com and log in as your user (e.g. `yourgithubusername`).

2. Click the **+** in the top-right → **New repository**.

3. Fill in:

   - **Repository name:** `homelab`
   - **Visibility:** **Private**

4. Under **Initialize this repository** / **Configuration**:

   - Do **not** add a README
   - Do **not** add a `.gitignore`
   - Do **not** add a license

5. Click **Create repository**.

You now have an **empty** repo on GitHub (no files).

---

## 4. Connect the local vault repo to GitHub (set origin remote)

Back in your vault folder on Windows:

1. Go to your vault folder in File Explorer:  
   `C:\Users\<username>\Documents\homelab-vault`

2. Right‑click → **Git Bash Here**.

3. Add the GitHub repo as `origin` and make sure the branch is `main`:

   ```bash
   git remote add origin https://github.com/yourgithubusername/homelab.git
   git branch -M main
   ```

4. Verify the remote:

   ```bash
   git remote -v
   ```

   You should see:

   ```text
   origin  https://github.com/yourgithubusername/homelab.git (fetch)
   origin  https://github.com/yourgithubusername/homelab.git (push)
   ```

---

## 5. First push to GitHub

1. Make sure everything you want is committed:

   ```bash
   git status
   # If there are changes:
   git add .
   git commit -m "Initial docs for homelab"
   ```

2. Push to GitHub for the first time:

   ```bash
   git push -u origin main
   ```

3. On first push, the **Git Credential Manager** will pop up:

   - A browser window may open asking you to authorize `git-ecosystem`.
   - Log in to GitHub if needed and approve.

4. When the push finishes, verify in the browser:

   - Go to `https://github.com/yourgithubusername/homelab`
   - You should see your folders and `.md` files from the vault.

---

## 6. Daily workflow (commit & push changes)

After editing notes in Obsidian (or in the vault), use this routine to sync to GitHub.

1. Open your vault folder:

   `C:\Users\<username>\Documents\homelab-vault`

2. Right‑click → **Git Bash Here**.

3. Run:

   ```bash
   git status
   git add .
   git commit -m "Short description of changes"
   git push
   ```

Typical use: do this when you finish a work session on your homelab so your notes are backed up and versioned.

---

## 7. New PC / reinstall – clone the repo

On a new machine (or after reinstalling Windows):

1. Install Git for Windows (see section 1).
2. Choose a folder where you want your vault (for example `C:\Users\<username>\Documents`).
3. Open **Git Bash** in that folder and clone your repo:

   ```bash
   git clone https://github.com/yourgithubusername/homelab.git
   cd homelab
   ```

4. Point Obsidian at this folder as a vault:
   - In Obsidian: **Open folder as vault**
   - Select the cloned folder (e.g. `C:\Users\<username>\Documents\homelab`)

From now on, the daily workflow is the same (section 6).

---

If you previously had multiple scattered Git/GitHub setup notes, you can replace them with this single runbook and keep it in your vault as the source of truth for how your homelab documentation is version-controlled.