![Argentum Wallet system requirements](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet System Requirements on Windows, macOS and Linux

Operating system versions, disk space and network needs for the client.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 runs on three 64-bit desktop platforms: Windows, macOS and Linux.

Argentum Wallet runs on 64-bit Windows 10 build 1909 or later, macOS 12 or later, and x64 Linux such as Ubuntu 20.04 or later. Plan for disk space for the full chain, a steady internet connection and the hours the first validation needs.

<!-- ARTICLE-BODY-BEGIN -->

## Minimum desktop versions

| Desktop | Minimum version | Package |
| --- | --- | --- |
| Windows | Windows 10 (1909) or later, 64-bit | EXE |
| macOS | macOS 12 or later | DMG |
| Linux | x64, Ubuntu 20.04 or later, or equivalent | ZIP |

Match the package to your desktop and its minimum version, then pick the file on the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download page for the current Argentum Wallet release</a>.

## Install steps for each supported desktop

On Windows, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md">Windows EXE install steps</a> run through the setup prompts and the first launch.

On Apple computers, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md">macOS DMG install steps</a> cover the disk image and the version check.

On Linux, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md">Linux ZIP install steps</a> cover extraction and the launch file.

## Disk space, connection and time

The client keeps the full chain on your disk and checks every block locally before it shows a balance. Chain data grows with every block, and the chain has produced blocks since June 2013. Keep free space on the data folder drive beyond the current chain size.

The first validation starts at genesis and takes hours. Outbound connections are enough to sync; a closed inbound port does not stop the client receiving blocks.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains why the first run takes hours and how to tell progress from a stall.

## What the client does not support

No 32-bit package is published. The release has one 64-bit package per desktop. There is no mobile app for Android or iOS, and there is no light client: every desktop install validates the full chain itself.

## FAQ

### Does the client need a fast internet connection?

A steady connection matters more than a fast one. The node downloads and checks blocks over time, and progress is written to disk so a restart continues from where it stopped.

### How much free disk space should I keep?

Plan for the chain folder to grow with every block, plus space for the wallet file and settings. The chain is the large part of the data folder.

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
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
