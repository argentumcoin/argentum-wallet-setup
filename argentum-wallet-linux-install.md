![Argentum Wallet Linux install guide](assets/argentum-wallet-guide-article-banner.png)

# Install Argentum Wallet on Linux: ZIP Package Steps

Extract the v4.14.6 ZIP, run the launch file and validate the chain.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 for Linux is published as a ZIP archive.

Install Argentum Wallet on Linux by extracting argentum-wallet-v4.14.6-linux.zip to a folder and running the launch file inside it. The package targets x64 Linux such as Ubuntu 20.04 or later, and the first launch validates the chain from genesis.

<!-- ARTICLE-BODY-BEGIN -->

## Extract the Linux ZIP package

Get the archive from the official release page. The file is named argentum-wallet-v4.14.6-linux.zip.

1. Extract argentum-wallet-v4.14.6-linux.zip into a folder you can write to.
2. Open the folder and check the package instructions for the launch file name.
3. Run the launch file from inside the extracted folder, not from the archive viewer.

The <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">get the current Argentum Wallet release</a> link leads to the ZIP archive and the other desktop packages.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">all-platform Argentum Wallet install steps</a> show the Windows and macOS routes beside this one.

## Distribution compatibility

The Linux package is built for x64 Linux and runs on Ubuntu 20.04 or later and equivalent distributions with the desktop libraries the client needs. On an older release or a different architecture, compile the source tree instead.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md">source build for Argentum Wallet</a> covers the Qt5 packages, Boost, OpenSSL and Berkeley DB versions the current source tag needs.

## Where Linux keeps wallet data

On Linux the client uses ~/.argentum/ as its data folder. wallet.dat holds the keys, argentum.conf holds settings and the chain data sits beside them.

The <a href="https://github.com/argentumcoin/argentum-wallet-backup/blob/HEAD/argentum-wallet-data-folder.md">Linux Argentum Wallet data folder</a> walkthrough shows the full path and how to open it.

## Headless machines and servers

For a machine without a desktop session, the source tree builds a daemon and command-line tools next to the Qt5 wallet. The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md">Argentum Wallet command line tools</a> cover argentumd, argentum-cli and argentum-tx.

## FAQ

### Should I run the client as root?

No. Run it as your normal desktop user so the data folder stays under your home directory at ~/.argentum/.

### Where is the configuration file on Linux?

It is argentum.conf inside ~/.argentum/. Create it as a plain text file when you need addnode lines or other node settings.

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

- [download Argentum Wallet for Linux](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md)
- [install Argentum Wallet on Windows](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-windows-install.md)
- [install Argentum Wallet on macOS](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md)
- [build Argentum Wallet from source](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-build-from-source.md)
- [Argentum Wallet command line tools](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-command-line.md)
