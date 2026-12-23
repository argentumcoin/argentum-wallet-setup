![Argentum Wallet command line guide](assets/argentum-wallet-guide-article-banner.png)

# Argentum Wallet Command Line: Daemon and CLI Builds

Run argentumd and the CLI tools on machines without a desktop.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current desktop release; the source tree builds the headless tools.

The Argentum source tree builds a daemon called argentumd and command-line tools called argentum-cli and argentum-tx, next to the Qt5 desktop wallet. Build the tree on the machine that needs them, then use the same argentum.conf and chain data as the desktop client.

<!-- ARTICLE-BODY-BEGIN -->

## Build argentumd, argentum-cli and argentum-tx

The source tree uses autotools and builds argentumd, argentum-cli and argentum-tx with the same Qt5 configure options as the desktop wallet. The build guide lists the compiler, Boost, OpenSSL and Berkeley DB versions the current source tag expects.

Follow the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md">build Argentum Wallet from source guide</a> on the headless machine, then check which binaries the build placed in the source tree.

## Where the daemon reads its settings

The daemon uses the same data folder and argentum.conf as the desktop client. On Linux that is ~/.argentum/, and on Windows it is %appdata%\Argentum. Addnode lines in argentum.conf apply to a headless node in the same way.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md">Argentum Wallet config file location</a> covers the file name and path on each system.

## Check peers and blocks from a terminal

When the node reports zero connections, it waits and shows no error. If the daemon has no peers, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md">Argentum Wallet not syncing checks</a> apply to a headless node too: add reachable peers in argentum.conf and restart.

To read how far validation has reached, the <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md">Argentum Wallet block height guide</a> explains the height and peer count the client reports.

## Match the source tag to the release

The matching source tag sits beside the packages on the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download page for the current Argentum Wallet release</a>. Build the source tag that matches the release you run so the daemon, the wallet and the data folder stay in step.

## FAQ

### Can I run Argentum Wallet without the desktop interface?

Yes. The source tree builds the daemon and CLI tools, which run on a server with no desktop session. They use the same chain data and settings file as the GUI.

### Does the release package include the command-line tools?

The published packages are the desktop wallet for Windows, macOS and Linux. Build the source tree when you need argentumd, argentum-cli or argentum-tx on a headless machine.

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

- [build Argentum Wallet from source](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md)
- [Argentum Wallet config file location](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-config-file.md)
- [Argentum Wallet not syncing checks](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-not-syncing.md)
- [Argentum Wallet block height guide](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-block-height.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
