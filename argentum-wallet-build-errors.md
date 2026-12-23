![Argentum Wallet build errors guide](assets/argentum-wallet-guide-article-banner.png)

# Fix Argentum Wallet Source Build Errors: Qt5, Boost and Berkeley DB

Resolve configure and first-run errors from the current source tree.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; build the source tag that matches it.

Most Argentum Wallet source build errors come from a dependency mismatch: Qt6 instead of Qt5, Boost older than 1.83, OpenSSL older than 3.0, or Berkeley DB 4.8 instead of 5.x for the current source. Match each library to the version the source tag expects, pass the Berkeley DB paths to configure, and build again.

<!-- ARTICLE-BODY-BEGIN -->

## Match each library to the source tag

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md">normal build sequence for Argentum Wallet</a> starts with autogen.sh and configure. When configure stops, read the last missing library or version in its output before you change anything.

Check the source tag against the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a>: the current source uses OpenSSL 3.0, Boost 1.83 or newer, Berkeley DB 5.x and C++14, while tags before 2026 expected OpenSSL 1.0.x, Boost around 1.58, GCC 5, C++11 and Berkeley DB 4.8.

## Qt5 versus Qt6 errors

The wallet interface targets Qt5 and the build system looks for Qt5 specifically. A Qt6-only system fails at configure or link time; install the Qt5 development packages and point configure at the Qt5 qmake path.

pkg-config errors about Qt or other libraries usually mean the .pc file path is missing, not that the library is absent. Check the .pc file path before you reinstall anything. A Qt plugin error at startup is a mismatch between the Qt5 runtime and the Qt5 build the binary was compiled against; run the binary from a terminal to see the loader message and point it at the matching Qt5 plugins.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">toolchain and desktop expectations for Argentum Wallet</a> list the supported targets and the disk space the client needs.

## Boost, OpenSSL and Berkeley DB failures

Boost headers and libraries fail fastest at configure time when the installed Boost is older than 1.83. OpenSSL 3.0 is the current expectation; the bignum code works against OpenSSL 1.1 and later, so old 1.0 headers fail.

Berkeley DB 5.x is the database library for the current source. The database holds wallet data, so match the major version the source tag uses rather than the newest one available. Pass the Berkeley DB include and library paths to configure explicitly, because the default search can find a different major version first.

## Wallet database errors at first run

Wallet database errors at first run come from a Berkeley DB mismatch between the build and the library on the system. Preserve the original wallet file before you investigate compatibility: copy <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md">the Argentum Wallet wallet.dat file</a> to a second location before you change libraries or rebuild.

If your platform has a published package, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">packaged desktop install steps</a> are the shorter route to a synced node.

## FAQ

### Does a failed build affect my wallet file?

No. The build works on the source tree, not on the data folder. Stop the client before any rebuild and keep a copy of wallet.dat apart from the machine.

### Where does the error message appear?

Configure prints missing libraries and version mismatches on its last lines before it stops. A first-run database or Qt plugin error appears in a terminal when you start the binary from there.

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
- [install Argentum Wallet from a package](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md)
- [what the Argentum Wallet wallet.dat file holds](https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-dat-file.md)
- [Argentum Wallet system requirements](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
