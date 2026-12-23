![Argentum Wallet macOS install guide](assets/argentum-wallet-guide-article-banner.png)

# Install Argentum Wallet on macOS: DMG Steps and Setup

Open the v4.14.6 disk image and move the client to Applications.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 for macOS is published as a DMG disk image.

Install Argentum Wallet on macOS by opening argentum-wallet-v4.14.6-macos.dmg, moving the app to Applications, and launching it. The client needs macOS 12 or later and starts validating the Argentum chain locally on the first start.

<!-- ARTICLE-BODY-BEGIN -->

## Mount the macOS disk image

Get the disk image from the official release page and open it. The file is named argentum-wallet-v4.14.6-macos.dmg.

1. Double-click argentum-wallet-v4.14.6-macos.dmg.
2. Drag Argentum Wallet to the Applications folder.
3. Open Argentum Wallet from Applications.

The <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">get the current Argentum Wallet release</a> link leads to the disk image and the other desktop packages.

## macOS version and processor needs

The macOS package requires macOS 12 or later. Allow disk space for the chain, which the client stores and validates on your Mac after the first launch.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">macOS Argentum Wallet system requirements</a> cover the supported version and the disk space the chain needs.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">all-platform Argentum Wallet install steps</a> show the same flow for Windows and Linux.

## Where macOS keeps the data

On macOS the client uses its configured data directory. That folder holds wallet.dat, argentum.conf and the chain data, the same layout that the Windows and Linux clients use.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">Argentum Wallet macOS data folder</a> guide shows how to find the folder from the client and what each file inside it does.

## First launch and sync on macOS

The client connects to peers and validates from genesis, so the first run takes hours. Keep the Mac awake and plugged in until the status bar height reaches the network tip.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains how validation runs and how to tell a slow sync from a stall.

## FAQ

### Can I run the Windows build on a Mac?

No. Use the macOS DMG from the release page. Running the Windows EXE through an emulation layer is not the install path.

### Does the macOS client need an account?

No. The keys are created on your Mac and stored in wallet.dat in the client data folder. There is no sign-up and no server copy of the file.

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

- [download Argentum Wallet for macOS](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md)
- [install Argentum Wallet on Windows](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md)
- [install Argentum Wallet on Linux](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md)
- [Argentum Wallet data folder on each system](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
