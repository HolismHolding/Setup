# Dev Setup

## Hardware Requirements

| Component | Minimum requirement | Recommended |
| --- | --- | --- |
| CPU | 4 cores | 16 cores |
| RAM | 16 GB | 32 GB |
| Storage | 128 GB SSD | 256 GB M.2 NVMe SSD |

---

- OS (Ubuntu)
    - Only 24.04.1 LTS
    - Only from [ubunto.com](https://ubuntu.com/download/desktop/thank-you?version=24.04.1&architecture=amd64&lts=true)
    - Create a bootable image
        - using [balenaEtcher](https://ubuntu.com/tutorials/install-ubuntu-desktop#3-create-a-bootable-usb-stick)
            - Download `.deb` file from the latest release on the [GitHub release page](https://github.com/balena-io/etcher/releases/)
    - Boot from your bootable USB
        - Usually Escape, F1, or Delete keys are used to enter BIOS
    - Choose **Install Ubuntu**
        - Select English (US)
    - No change in **Accessibility in Ubuntu**
    - Keyboard layout
        - English (US)
        - Keyboard variant
          - English (US)
    - DO NOT Connect to the Internet
        - Reason: faster installation and async update after installation
    - Choose **Install Ubuntu**
    - Choose **Interactive Installation**
    - Choose **Default selection**
    - Select none in **Install recommended proprietary software**
    - Choose **Erase disk and install Ubuntu**
        - Always be ready to lose your machine
        - Advanced features
            - None
    - User name = dev (all lowercase)
    - Computer name = local (all lowercase)
        - This means that your prompt would become `dev@local:` (all lowercase)
    - Do not change the username
    - Set password to 100 (you will be asked for it frequently)
    - **CHOOSE** Require my password to login
    - Where are you?
        - Choose Tehran
        - Press **Continue**
    - Hit **Install**
    - Wait for the installation
    - Hit **Restart now**
    - Remove flash and hit Enter
    - Login
    - Hit **Next**
    - Do not **Enable Ubuntu Pro**
        - Select **Skip for now**
    - **DO NOT** help Ubuntu
        - Select **No, don't share system data**
    - Hit **Finish**

---

- Connect to WiFi
- Setup [shecan.ir](https://shecan.ir/tutorials/)
    - Disconnect & reconnect the WiFi
    - Alternatively you can use https://403.online/
    - Or you can check https://filtershekan.sbs/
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
