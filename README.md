# Dev Setup

## Hardware Requirements

| Component | Minimum requirement | Recommended |
| --- | --- | --- |
| CPU | 4 cores | 16 cores |
| RAM | 16 GB | 32 GB |
| Storage | 128 GB SSD | 256 GB M.2 NVMe SSD |

---

## Ubuntu Desktop 24.04 LTS

### Download

Download the latest **Ubuntu Desktop 24.04 LTS** ISO from the [official Ubuntu 24.04 releases page](https://releases.ubuntu.com/24.04/). Select the **Desktop image for 64-bit PC (AMD64)** marked **standard download**.

### Create a bootable USB drive

Use a USB drive with at least 12 GB of capacity, as recommended in the [Ubuntu installation guide](https://ubuntu.com/tutorials/install-ubuntu-desktop).

> **Warning:** Flashing the USB drive erases its contents. Back up its files before continuing.

1. Download [balenaEtcher](https://etcher.balena.io/) for your current operating system and open it.
2. Insert the USB drive and select the downloaded Ubuntu ISO in Etcher.
3. Select the USB drive as the target. Check its name and capacity before clicking **Flash!**
4. Wait for validation to finish, then safely eject the drive.

### Install Ubuntu

1. Insert the USB drive into the development machine and restart it. If the installer does not start, open the boot menu during startup (usually **F12**) and select the USB drive.
2. Select **English**, keep the default accessibility settings, and choose **English (US)** for both the keyboard layout and variant.
3. Stay offline during installation. Connect to the network after the first login.
4. Choose **Install Ubuntu**, then **Interactive installation** and **Default selection**. Leave the optional proprietary software unchecked.

> **Warning:** The next step erases all partitions, operating systems, and files on the selected disk. Continue only on a dedicated development machine after verifying your backup. Stop if you need to keep any existing partitions.

5. Choose **Erase disk and install Ubuntu**. Verify the target disk by model and capacity. Leave **Advanced features** set to **None**.
6. Set the username to `dev` and the computer name to `local`, both lowercase. Choose a strong, unique password and enable **Require my password to log in**.
7. Select **Tehran** as the time zone. Review the disk and installation settings before clicking **Install**.
8. When installation finishes, choose **Restart now**. Remove the USB drive when prompted and press **Enter**.

### First login

1. Sign in as `dev` and select **Next**.
2. Select **Skip for now** on the Ubuntu Pro screen.
3. Choose **No, don't share system data**, then select **Finish**.

---

## Internet Configuration

1. Connect to Wi-Fi or Ethernet.
2. Follow the [Shecan instructions for Ubuntu](https://shecan.ir/tutorials/) to configure DNS on the active connection. Alternatives include [403](https://403.online/) and [Filtershekan](https://filtershekan.sbs/).
3. Disconnect and reconnect to apply the DNS settings.
4. Open the [setup script](https://raw.githubusercontent.com/HolismHolding/Setup/main/Dev) in your browser. Confirm that the file starts with `#!/bin/bash` before continuing.

If access is blocked, see the team's [Internet guide](https://github.com/HolismHolding/Docs/blob/main/Holding/Internet.md) for additional options.

---

- Install the software using our installation script
    - `sudo mkdir - p /Temp`
    - `sudo chmod 777 /Temp`
    - `cd /Temp`
    - `wget https://raw.githubusercontent.com/HolismHolding/Setup/main/Dev -O Setup`
    - `sudo chmod 777 Setup`
    - `sudo ./Setup`
    - `./Setup`
    - `sudo ./Setup`
    - Run our `./Setup` command once with `sudo`, and once without it. It's idempotent.

- Docker
    - In case of permission denied
        - test with `sudo` and make sure it works
        - if it works with `sudo`, run these commands
            - `sudo gpasswd -a $USER docker`
            - `newgrp docker`
            - `sudo groupadd docker`
            - `sudo usermod -aG docker ${USER}`
            - `sudo usermod -aG docker $USER`

- Git
    - Generate keys and add your public key to GitHub
        - Open terminal
        - `ssh-keygen -t ed25519 -C "your-email"`
        - Enter 3 times
            - Accept default filename
            - Empty password
            - Empty password, again
        - GitHub
            - Settings
            - SSH and GPG keys
            - New SSH Key
            - `cat ~/.ssh/id_ed25519.pub`
            - Copy/paste your public key there
            - New SSH Key
            - This time, select the `Signing Key` from the drop down (Key type)
            - Copy/paste your public key there
        - Run `ssh -T git@github.com` to test the connection
    - Introduce yourself to git
        - `git config --global user.email "your-email-of-github-here"`
        - `git config --global user.name "your name here"`
    - Add your PAT token to /LocalSecrets/GitHubAccessToken
        - `sudo mkdir /LocalSecrets`
        - `sudo chmod 777 /LocalSecrets`
        - Go to github.com
        - Profile
        - Settings
        - Developer settings
        - Personal access tokens
        - Generate new token (classic)
        - Note => RepositoryCloningToken
        - Expiration => No expiration
        - Scope => repo (full)
        - Copy your PAT
        - `micro /LocalSecrets/GitHubAccessToken`
        - Paste it
        - Save it

- Chrome
    - Do not send crash reports
    - Sign in
    - Extensions
        - JSONViewer
        - Grammarly
        - React Developer Tools
    - Add breakpoints
        - These numbers are for width
        - Leave the height as the default value
        - 1. xs (360)
        - 2. sm (640)
        - 3. md (768)
        - 4. lg (1024)
        - 5. xl (1280)
        - 6. xxl (1536)
    - If you prefer dark mode, you can make all sites appear dark:
        - chrome://flags
        - Search for dark
        - Set to `enabled`
        - Relaunch
        - Or install the [Dark Reader](https://chromewebstore.google.com/detail/dark-reader/eimadpbcbfnmbkopoojfekhnkhdbieeh?hl=en&pli=1) extension

- VS Code
    - DO NOT turn on the sync
    - **DO NOT** install any other extensions on VS Code

- RustDesk
    - Settings
        - Network
            - ID server: iranrustdesk.ir
            - Relay server: iranrustdesk.ir

- Clone
    - `sudo mkdir /HolismHolding`
    - `sudo chmod 777 /HolismHolding`
    - `cd /HolismHolding`
    - `git clone git@github.com:HolismHolding/Commands`
    - `git clone git@github.com:HolismHolding/Scripts`
    - `git clone git@github.com:HolismHolding/Setup`
    - `Install`
    - `Update`
    - `RecloneHolism`

---

## Happy coding!
