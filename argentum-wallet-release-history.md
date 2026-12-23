![Argentum Wallet release history guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Release History and Latest Version

The current v4.14.6 release and the earlier dated versions.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, published on 17 December 2026.

The current Argentum Wallet release is v4.14.6, published on 17 December 2026 for Windows, macOS and Linux. Earlier dated releases are 4.14.5.1 on 1 July 2026 and 4.14.5 on 6 November 2018; no client release was published between November 2018 and July 2026.

<!-- ARTICLE-BODY-BEGIN -->

## Current version and dated releases

| Version | Date | Notes |
| --- | --- | --- |
| v4.14.6 | 17 December 2026 | Current release; Windows EXE, macOS DMG, Linux ZIP |
| 4.14.5.1 | 1 July 2026 | Modernized toolchain; Linux and Windows binaries including the Qt5 GUI |
| 4.14.5 | 6 November 2018 | Last release before the gap |

The current release page is the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download page for the current Argentum Wallet release</a>, and it hosts all three desktop packages.

To move an existing install to it, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md">Argentum Wallet update steps</a> start with a wallet.dat copy.

## What the 2026 releases changed

The 2026 releases brought the tree onto a modern toolchain: GCC 13 or Clang, OpenSSL 3.0, Boost 1.83 or newer, Berkeley DB 5.x and C++14. No consensus rules changed, so the chain, the address format and the wallet file kept working across the gap.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-history-2018-2026.md">Argentum Wallet history from 2018 to 2026</a> explains the years with no client release.

## Clients that predate the version 4 fork

A build from before the version 4 fork boundary syncs to the old chain and cannot send or receive on the current one. The remedy is the current release, not a reconfiguration.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">pre-4.x Argentum Wallet client limits</a> cover that boundary and what an old install can still do.

## Check that a release is official

Confirm any file against the release page and its SHA-256 values.

The <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">official Argentum Wallet download check</a> confirms a file's name, size and SHA-256 value before you run it.

## FAQ

### Is Argentum Wallet still maintained?

Yes. Releases 4.14.5.1 and v4.14.6 resumed active desktop development, and fixes land in the desktop build first. The chain never depended on client releases to keep producing blocks.

### How do I know which version is newer than mine?

Compare your build against the dated table above and on the release page. A build that is not on the release list is not one this project published.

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

- [update Argentum Wallet to the current release](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-update-guide.md)
- [Argentum Wallet history from 2018 to 2026](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-history-2018-2026.md)
- [old Argentum Wallet client fix](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md)
- [verify the official Argentum Wallet download](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
