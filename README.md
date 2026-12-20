# Dev Setup

## Hardware Requirements

| Component | Minimum requirement | Recommended |
| --- | --- | --- |
| CPU | 4 cores | 16 cores |
| RAM | 16 GB | 32 GB |
| Storage | 128 GB SSD | 256 GB M.2 NVMe SSD |

---

## Ubuntu Desktop LTS

Download [Ubuntu Desktop LTS](https://ubuntu.com/download/desktop) (AMD64).

### Bootable USB

1. Check the [USB requirements](https://ubuntu.com/tutorials/install-ubuntu-desktop). Back up the USB drive. Flashing erases it.
2. Open [balenaEtcher](https://etcher.balena.io/) and select the Ubuntu ISO.
3. Select the USB drive, check its name and capacity, then click **Flash!**
4. Eject the drive after validation.

### Install Ubuntu

1. Boot from the USB drive. Use the boot menu if needed (usually **F12**).
2. Select **English** and keep the default accessibility settings.
3. Set both keyboard layout and variant to **English (US)**.
4. Stay offline until first login.
5. Choose **Install Ubuntu** → **Interactive installation** → **Default selection**.
6. Skip proprietary software.
7. **Back up your files and verify the disk model and capacity. The next step erases the entire disk.**
8. Select **Erase disk and install Ubuntu**. Leave **Advanced features** at **None**.
9. Use `dev` for the username and `local` for the computer name.
10. Set a strong, unique password and require it at login.
11. Select **Tehran**, review the settings, then select **Install**.
12. Select **Restart now**. When prompted, remove the USB drive and press **Enter**.

### First login

1. Sign in as `dev` and select **Next**.
2. Skip Ubuntu Pro.
3. Select **No, don't share system data** → **Finish**.

---

## Internet

1. Connect via Wi-Fi or Ethernet.
2. Set up [Shecan](https://shecan.ir/tutorials/), [403](https://403.online/), or [Filtershekan](https://filtershekan.sbs/).
3. Disconnect and reconnect.
4. Open the [setup script](https://raw.githubusercontent.com/HolismHolding/Setup/main/Dev). Check that it starts with `#!/bin/bash`.

For connection issues, see the [Internet guide](https://github.com/HolismHolding/Docs/blob/main/Holding/Internet.md).

---

## Automated Setup

Run as `dev` in a terminal.

```bash
sudo mkdir -p /Temp &&
sudo chmod 777 /Temp &&
cd /Temp &&
wget https://raw.githubusercontent.com/HolismHolding/Setup/main/Dev -O Setup &&
sudo chmod 777 Setup &&
bash Setup
```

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
