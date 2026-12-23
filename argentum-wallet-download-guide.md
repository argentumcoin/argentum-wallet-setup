![Argentum Wallet download guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Download Guide: Windows, macOS and Linux

Pick the right desktop package and confirm the file before you run it.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, published on 17 December 2026.

Download Argentum Wallet from the official release page. Windows uses an EXE installer, macOS uses a DMG disk image, and Linux uses a ZIP archive. All three packages are version v4.14.6 and validate the Argentum chain locally on your machine.

<!-- ARTICLE-BODY-BEGIN -->

## Which package matches your desktop

Each package is built for one operating system and one file format. Confirm that the file came from the place described in <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">confirm the official Argentum Wallet download</a> before you save it.

| Desktop | File | Size |
| --- | --- | --- |
| Windows | argentum-wallet-v4.14.6-win-setup.exe | 13.7 MB |
| macOS | argentum-wallet-v4.14.6-macos.dmg | 32.0 MB |
| Linux | argentum-wallet-v4.14.6-linux.zip | 20.4 MB |

## What each file format does

The Windows EXE opens a setup program, the macOS DMG opens a disk image that you copy to Applications, and the Linux ZIP extracts to a folder with a launch file. After you pick a file, follow <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">the desktop install steps for your system</a>.

## Check your computer before you download

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">Argentum Wallet system requirements</a> cover 64-bit Windows 10, macOS 12 and x64 Linux. Allow disk space for the full chain and a steady connection for the first sync.

## Get the current release

Every package comes from <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a>, and v4.14.6 is the current version for all three desktops.

When the client opens, walk through the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-setup-checklist.md">post-install Argentum Wallet setup checklist</a> before you fund an address.

## FAQ

### Do I need to install anything else first?

No. The desktop package contains the Qt5 wallet and the libraries it needs. You need a supported 64-bit desktop and an internet connection for the first sync.

### Should I keep the downloaded file?

Keep the file under its original name until the wallet is set up. The file name and the SHA-256 value identify the exact release package.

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

- [install Argentum Wallet on Windows](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md)
- [install Argentum Wallet on macOS](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md)
- [install Argentum Wallet on Linux](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md)
- [check the Argentum Wallet system requirements](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
