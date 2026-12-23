![Argentum Wallet update guide](assets/argentum-wallet-guide-article-banner.png)

# How to Update Argentum Wallet and Check Your Version

Back up wallet.dat, install v4.14.6 and confirm the build you run.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release, published on 17 December 2026.

Update Argentum Wallet by copying wallet.dat to a second location, closing the client, installing the current v4.14.6 package, and reopening the client. Your wallet file carries across the update. A client from before the version 4 fork boundary cannot send or receive on the current chain, so the current release is the fix.

<!-- ARTICLE-BODY-BEGIN -->

## Back up before you update

Copy wallet.dat from the data folder to two separate locations before you install anything new. Close the client fully first, including any daemon, so the copy is consistent.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md">Argentum Wallet wallet.dat backup steps</a> cover the copy and the two-location rule.

## Install the current release

Download the package for your desktop and run it. On Windows run the EXE, on macOS open the DMG and replace the app, and on Linux extract the ZIP into a fresh folder and run the launch file.

Install v4.14.6 from the official <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> page and run the package for your desktop.

An older wallet file generally opens unchanged in the new build; the steps in <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md">open an old Argentum Wallet file</a> cover the checks.

## Check your version against the release list

Open the client and compare your build with the dated list of releases. Any build missing from that list did not come from this project's releases.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-release-history.md">Argentum Wallet release history</a> dates every recorded version, from 4.14.5 in November 2018 through 4.14.5.1 in July 2026 to v4.14.6.

## Why a 2018 build cannot send

A client older than the version 4 fork boundary syncs to the chain it knows and cannot send or receive on the current chain. Reinstalling the same 2018 build reproduces the same failure; the version has to change.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md">old Argentum Wallet client fix</a> explains what happens to a 2018 install and its backup.

## FAQ

### Does updating replace my wallet file?

No. The package replaces the software, and wallet.dat stays in the data folder. Keep the backup copy until the new client shows your addresses and balance.

### Do I need to sync again after updating?

The new client uses the same chain data folder and catches up from the height stored there. It closes the gap to the tip and then shows current balances.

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
- [back up Argentum Wallet wallet.dat](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-backup-guide.md)
- [old Argentum Wallet client fix](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-old-version.md)
- [open an old Argentum Wallet file](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-old-wallet-file.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
