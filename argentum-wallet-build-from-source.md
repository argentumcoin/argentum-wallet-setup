![Argentum Wallet build from source guide](assets/argentum-wallet-guide-article-banner.png)

# Build Argentum Wallet from Source on Linux and Windows

Dependencies, Qt5 configure options and the binaries a source build produces.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 is the current release; the source tree in the repository matches it.

Build Argentum Wallet from source with the autotools files in the repository: run autogen.sh, configure with Qt5 enabled, then make. The current source expects a modern C++14 toolchain (GCC 13 or Clang), Qt5, Boost 1.83 or newer, OpenSSL 3.0 and Berkeley DB 5.x, and it produces argentumd, argentum-cli, argentum-tx and the Qt5 wallet.

<!-- ARTICLE-BODY-BEGIN -->

## What the current source tag needs

| Dependency | Version for the current source |
| --- | --- |
| Compiler | GCC 13 or Clang, C++14 |
| Qt | Qt5 development packages |
| Boost | 1.83 or newer |
| OpenSSL | 3.0 |
| Berkeley DB | 5.x |
| Also listed | protobuf, libqrencode |

The source tree has configure.ac, Makefile.am, autogen.sh, contrib, depends, doc, qa, share and src. It builds the daemon and utilities argentumd, argentum-cli and argentum-tx, and the Qt5 wallet is part of the source build options.

If configure stops on a missing library, the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-errors.md">Argentum Wallet source build errors</a> cover the usual Qt5, Boost and Berkeley DB failures.

## Build sequence on Linux and Windows

1. Install the build tools, Qt5 development packages, Boost 1.83 or newer, OpenSSL 3.0 headers and Berkeley DB 5.x.
2. Run ./autogen.sh in the source folder.
3. Run ./configure with the Qt5 wallet enabled, passing the Berkeley DB include and library paths when the default search finds another version.
4. Run make and check which binaries the build produced.

On Linux, the distribution package manager supplies those libraries. On Windows, build natively with Qt5 and the current dependency versions, or use the published package when you want a working wallet rather than a build exercise.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md">Argentum Wallet command line tools</a> come from the same build and read the same argentum.conf.

## Desktop targets and the packaged route

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">desktop targets for Argentum Wallet</a> are the platforms that have published packages. Source builds cover platforms and distributions without one.

For most people the <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">packaged desktop install steps</a> are shorter than a compile and need no toolchain.

Start from the source tag that matches the <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> so the binaries and the wallet format stay in step.

## FAQ

### Is building Argentum Wallet from source supported?

Yes. Source builds are a supported route for platforms without a package and for operators who want the daemon and CLI tools. Match the dependency versions to the source tag before you compile.

### Where do the built binaries go?

The build places argentumd, argentum-cli, argentum-tx and the Qt5 wallet binary in the source tree. Run the daemon with the same data folder you plan to keep.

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

- [fix Argentum Wallet source build errors](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-errors.md)
- [install Argentum Wallet from a package](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md)
- [Argentum Wallet command line tools](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md)
- [Argentum Wallet system requirements](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md)
- [download the latest Argentum Wallet release](https://github.com/argentumcoin/argentum-wallet/releases/latest)
