![Argentum Wallet setup guides](assets/argentum-wallet-guides-how-to-hub-banner.png)

# Argentum Wallet setup guides: download, install and update

Fourteen guides that take Argentum Wallet from the release page to a funded, backed-up desktop wallet.

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


> Start with the current v4.14.6 package, then follow the guide for your desktop.

## What these setup guides solve

Getting Argentum Wallet running on a desktop has a few separate jobs: choose the right package, run the installer prompts, let the chain validate and update without losing the wallet. This hub holds one guide for each job, written for Windows, macOS and Linux.

The guides start with the download itself and explain which file matches each desktop, then walk through the EXE, DMG and ZIP prompts step by step. They list the system requirements for each platform, cover the optional source build and its daemon and command-line tools, and explain how updates and the dated release list work. Every guide states the same first fix for a stuck client: download and run the current v4.14.6 release before changing any setting on the machine.

The pages are plain steps and short answers. Where a guide refers to another page in this hub or in the sync and backup hubs, it links straight to it.

## Every setup guide, grouped by task

### Download and install

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md">Argentum Wallet download guide</a> matches each desktop to the right package and filename on the release page. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">desktop install guide</a> covers the prompts on all three platforms from the installer to the main window.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md">Windows install guide</a> walks through the EXE setup steps, SmartScreen and the first run. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md">macOS install guide</a> covers the DMG, the Applications folder and the first launch. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md">Linux install guide</a> covers the ZIP package and the first run on Ubuntu 20.04 or later.

### Requirements and alternatives

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">system requirements page</a> lists the supported version of each desktop and the disk space the chain needs. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-mobile-app.md">mobile app page</a> answers the Android and iOS question and names the desktop package for each device. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md">command line guide</a> explains the argentumd daemon and the argentum-cli and argentum-tx tools.

### Build from source

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md">build from source guide</a> compiles the daemon, the command-line tools and the Qt5 wallet on Linux and Windows. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-errors.md">build errors guide</a> fixes the common Qt5, Boost and Berkeley DB failures that stop the build.

### Update, versions and history

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md">update guide</a> shows how to install a newer release, check which version you run and keep wallet data. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md">release history page</a> lists the dated releases and the current version. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-history-2018-2026.md">history of the 2018 to 2026 gap</a> explains what changed while the client line paused. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md">setup checklist</a> lists the checks to finish before you fund an address.

## Common problems and quick fixes

| Symptom | Fix |
| --- | --- |
| The installer will not start on Windows | Read the Windows install guide; SmartScreen needs More info, then Run anyway. |
| The macOS app will not open after the move to Applications | Right-click the app and choose Open, as the macOS install guide describes. |
| The Linux archive will not run after extraction | Make the program executable before the first start, as the Linux install guide describes. |
| The client says it is already running | Close the old window and the tray icon, then start the current v4.14.6 release again. |
| An old version will not send ARG | Move to the current release; the old client notes in the sync hub explain why. |

## Questions people ask

### Which file do I download for my computer?

Windows takes the EXE installer, macOS takes the DMG disk image and Linux takes the ZIP package. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md">download guide</a> lists the exact filename for each.

### Do I need to remove the old version before I update?

Install the current v4.14.6 release over the old one and keep the data folder in place, so wallet.dat and the chain stay where they are. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md">update guide</a> gives the order.

### Can I build the wallet from source instead?

Yes, the source tree builds the daemon, the command-line tools and the Qt5 desktop wallet. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md">source build guide</a> lists the toolchain and libraries.

## How to install Argentum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe">argentum-wallet-v4.14.6-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `d9102148316e881b74f51bffc10fc3a6be7825185a17a62660403f7123acdf3a`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg">argentum-wallet-v4.14.6-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `e35d25a1eec5e599436e41afa9bff2479179ce994f6ddb28e3b937606770a67a`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip && unzip -o app.zip && chmod +x Argentum-Qt && ./Argentum-Qt
```

Manual install:
1. Download <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip">argentum-wallet-v4.14.6-linux.zip</a>.
2. Extract the archive.
3. Run `Argentum-Qt`.

Check the download: run the command below and compare the result with `844c307a507f38ce7495ca4d00ac888294a07997d86a7ce6de19088e0c03a60f`.

```bash
sha256sum app.zip
```


## About and license

These guides describe the desktop installation of Argentum Wallet, the official client for the Argentum (ARG) proof-of-work chain. Release packages come from the argentumcoin release page, and every download has a published SHA-256 checksum to compare. The guides and the client are released under the MIT license.
