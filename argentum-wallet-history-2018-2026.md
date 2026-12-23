![Argentum Wallet history 2018 to 2026 guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet History: The 2018 to 2026 Release Gap

What happened between the 2018 and 2026 client releases.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6, published on 17 December 2026, is the current release.

Argentum Wallet published no client release between 4.14.5 on 6 November 2018 and 4.14.5.1 on 1 July 2026. The chain produced blocks throughout, so holders who kept wallet.dat kept their keys while the desktop software was not renewed. The current release is v4.14.6.

<!-- ARTICLE-BODY-BEGIN -->

## The dated record

- 6 November 2018: 4.14.5, the last release before the gap, with a Windows installer.
- November 2018 to July 2026: no client release; the chain keeps producing blocks and mining continues.
- Around 2021: a community node tracker and a DNS seeder appear, run by individuals rather than the project.
- 2023: an explorer outage is reported; each explorer depended on one person's server staying online.
- 1 July 2026: 4.14.5.1, the first published client in eight years, with a modernized toolchain.
- 17 December 2026: v4.14.6, the current release.

## Why the gap looked different from a node

Consensus, mining and balance ownership never needed a client release. Blocks are accepted by the network, not approved by a company, so holders who kept a wallet file kept their keys. What stopped was the renewal work: packaged builds, dependency updates against newer systems and fixes for peer discovery.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md">dated Argentum Wallet release list</a> records what shipped and when for every dated version in the record.

A 2018 install still syncs to the chain it knows, but the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">old Argentum Wallet client cannot send</a> on the current chain.

## What the gap means for old installs

Fixes after 2018 went into the 2026 builds: a modern compiler and library set, and packaged Windows and Linux binaries including the Qt5 wallet. Any 2018 install needs an update before it can transact.

A phrase from before the 2016 format change cannot restore; the <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md">Argentum Wallet seed phrase limit</a> explains why wallet.dat matters.

## What the gap means for your wallet today

Keys did not move and the wallet file did not expire. One exception is the seed phrase: a phrase written before the 2016 BIP32 version-byte change cannot restore a wallet in later builds, so the wallet.dat file is the artifact that matters.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet backup guide</a> shows how to copy wallet.dat to a second location now.

The current release is v4.14.6; get it from <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a>.

## FAQ

### Did the Argentum chain stop during the gap?

No. The chain produced blocks continuously through the years with no client release, and mining continued. The gap was in client publishing, not in the network.

### Why was there no Argentum Wallet release between 2018 and 2026?

Client maintenance stopped after the November 2018 release, and nothing that depends on a client was renewed until July 2026. The chain kept running because blocks never depended on new client builds.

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

- [Argentum Wallet release history](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md)
- [old Argentum Wallet client fix](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md)
- [Argentum Wallet seed phrase limit](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-seed-phrase.md)
- [back up Argentum Wallet wallet.dat](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
