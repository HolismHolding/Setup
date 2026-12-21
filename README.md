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

## Docker

Run `docker ps`. If you get `permission denied` and `sudo docker ps` works, run:

```bash
sudo groupadd -f docker
sudo usermod -aG docker "$USER"
```

After running both commands, log out of Ubuntu and log back in (or reboot). Check that `id -nG` includes `docker`, then retry `docker ps`.

The [docker group](https://docs.docker.com/engine/install/linux-postinstall/) grants root-level access.

## Git

### SSH key

1. If you don't already have `~/.ssh/id_ed25519`, run `ssh-keygen -t ed25519 -C "your-email"`. Accept the default path and choose a passphrase.
2. Run `cat ~/.ssh/id_ed25519.pub` and copy the public key.
3. Add it twice in [GitHub SSH settings](https://github.com/settings/keys), once as an **Authentication Key** and once as a **Signing Key**.
4. Run `ssh -T git@github.com` and check the username in the reply.

### Git identity

```bash
git config --global user.email "your-github-email"
git config --global user.name "Your Name"
```

### GitHub token for Clone

1. Create a [classic token](https://github.com/settings/tokens/new) named `RepositoryCloningToken` with the `repo` scope. Set an expiration date.
2. Open the token file as `dev`.

```bash
sudo mkdir -p /LocalSecrets
sudo chmod 777 /LocalSecrets
touch /LocalSecrets/GitHubAccessToken
chmod 600 /LocalSecrets/GitHubAccessToken
micro /LocalSecrets/GitHubAccessToken
```

3. Paste only the token and save.

## Chrome

1. Disable crash reporting and sign in.
2. Install JSONViewer, Grammarly, and React Developer Tools.
3. In DevTools, add these screen widths. Keep the default height.

| Breakpoint | xs | sm | md | lg | xl | xxl |
| --- | --- | --- | --- | --- | --- | --- |
| Width (px) | 360 | 640 | 768 | 1024 | 1280 | 1536 |

## VS Code

- Keep **Settings Sync** off.
- Do not install additional extensions.

## RustDesk

In **Settings → Network**, set both **ID server** and **Relay server** to `iranrustdesk.ir`.

## Clone

Open a new terminal and run the following commands.

```bash
sudo mkdir -p /HolismHolding
sudo chmod 777 /HolismHolding
cd /HolismHolding
git clone git@github.com:HolismHolding/Commands
git clone git@github.com:HolismHolding/Scripts
git clone git@github.com:HolismHolding/Setup
Install
Update
```

**Back up local work before running `RecloneHolism`.** It deletes repositories under `/HolismHolding` except `Commands` and `Scripts`, then clones them again.

---

## Happy coding!
