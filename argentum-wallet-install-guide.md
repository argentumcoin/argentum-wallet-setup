![Argentum Wallet install guide](assets/argentum-wallet-guide-article-banner.png)

# How to Install Argentum Wallet: Desktop Setup Guide

Install the v4.14.6 desktop client on Windows, macOS or Linux.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, with one package for each desktop.

Install Argentum Wallet by downloading the package for your operating system, running the installer or extracting the archive, and then opening the client. The first launch starts local chain validation, which takes hours. You need no account, email or sign-up.

<!-- ARTICLE-BODY-BEGIN -->

## Before the installer runs

The current release ships one package per desktop. Pick your file from the release page after you <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">get the current Argentum Wallet release</a>. Keep the package under its original name and check that it matches your operating system before you open it.

The client validates the chain on your own computer. The installation is therefore short, while the first sync is the part that takes time and disk space.

## Install steps by operating system

1. Windows: run argentum-wallet-v4.14.6-win-setup.exe and follow the setup prompts.
2. macOS: open argentum-wallet-v4.14.6-macos.dmg, copy the app to Applications, then open it.
3. Linux: extract argentum-wallet-v4.14.6-linux.zip to a folder, then run the launch file inside it.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md">Windows EXE install walkthrough</a> covers the setup prompts and the first launch.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md">macOS DMG install steps</a> cover the disk image and the version the client needs.

For archives, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md">Linux ZIP package install guide</a> shows where to extract the files before you run them.

## Let the node validate

The first launch connects to peers and starts validating the chain block by block from genesis. A fresh install can show zero peers or few peers at first, and the height climbs over several hours. Leave the computer awake while it works; progress is written to disk, so a restart continues from where it stopped.

When the height reaches the network tip, run the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md">checks after installing Argentum Wallet</a> before you send ARG to any address.

## FAQ

### Do I need an account to use Argentum Wallet?

No. Keys are generated on your computer and stored in wallet.dat inside the data folder. There is no sign-up, email or identity check, and no server holds a copy of your keys.

### Can I install Argentum Wallet alongside an older version?

Yes, but two installs share the same data folder by default and compete for its files. Give the second copy its own data folder, or run only one client at a time.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [download Argentum Wallet for Windows, macOS and Linux](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md)
- [install Argentum Wallet on Windows](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md)
- [install Argentum Wallet on macOS](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md)
- [install Argentum Wallet on Linux](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md)
- [post-install Argentum Wallet setup checklist](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md)
