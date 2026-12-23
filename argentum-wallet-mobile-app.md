![Argentum Wallet mobile app guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Mobile App: Android and iOS Availability

Why Argentum Wallet is desktop-only and what to use instead.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, with desktop packages for Windows, macOS and Linux.

There is no Argentum Wallet app for Android or iOS. Each desktop client validates the full Argentum chain locally, and no light client exists for mobile, so the wallet runs on 64-bit Windows, macOS and Linux desktops.

<!-- ARTICLE-BODY-BEGIN -->

## Which platforms have a client

The release has three packages: an EXE for Windows, a DMG for macOS and a ZIP for Linux. A phone cannot hold the chain, and no light client exists for this network.

## Why the phone stores cannot help

The wallet keeps keys in wallet.dat on your computer and shows a balance only after it has validated every block from genesis. That design needs a desktop with disk space and time for the first sync.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md">what Argentum Wallet is guide</a> explains local validation, self-custody and the three desktop packages.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">desktop platforms Argentum Wallet supports</a> are 64-bit Windows, macOS and Linux, and nothing else.

## What to do on a phone or tablet

Do not enter a seed phrase or private key into a website or an app that offers to hold ARG for you. The keys belong in wallet.dat on your own desktop, and the current packages cover all three desktop systems.

Get the client only from the release page after you <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">verify the official Argentum Wallet download</a> and its checksum.

Pick the package for your computer from <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a>.

## Servers and scripts

For machines with no desktop, the source tree builds a daemon and CLI tools; the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md">Argentum Wallet command line tools</a> cover that route.

## FAQ

### Is there an Android or iOS app for Argentum Wallet?

No. No Android or iOS client exists, and no mobile app is in the release. Use a Windows, macOS or Linux desktop package.

### Can I watch my balance on a phone?

No. The wallet runs and validates on the desktop and keeps keys in the local wallet file. A balance shown by a phone app would come from a server holding your keys or watching your addresses, which is a different custody model.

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

- [what Argentum Wallet is](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-guide.md)
- [Argentum Wallet system requirements](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md)
- [Argentum Wallet command line tools](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md)
- [verify the official Argentum Wallet download](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
