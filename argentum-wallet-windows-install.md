![Argentum Wallet Windows install guide](assets/argentum-wallet-guide-article-banner.png)

# Install Argentum Wallet on Windows: EXE Steps and First Run

Run the v4.14.6 setup file and start local chain validation.

## Downloads - v4.14.6

<p align="center"><a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`argentum-wallet-v4.14.6-win-setup.exe`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`argentum-wallet-v4.14.6-macos.dmg`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`argentum-wallet-v4.14.6-linux.zip`](https://github.com/argentumcoin/argentum-wallet/releases/latest/download/argentum-wallet-v4.14.6-linux.zip) |


Argentum Wallet v4.14.6 for Windows is published as a single EXE setup file.

Install Argentum Wallet on Windows by running argentum-wallet-v4.14.6-win-setup.exe, following the setup prompts, and opening the client from the Start menu. The first start begins validating the Argentum chain on your computer, so expect hours before the balance is current.

<!-- ARTICLE-BODY-BEGIN -->

## Run the Windows setup file

The setup file comes from the official <a href="https://github.com/argentumcoin/argentum-wallet/releases/latest">download the latest Argentum Wallet release</a> and is named argentum-wallet-v4.14.6-win-setup.exe.

1. Double-click argentum-wallet-v4.14.6-win-setup.exe in your Downloads folder.
2. Follow the setup prompts and choose the install folder.
3. Start Argentum Wallet from the Start menu.

## Windows version and disk needs

The package runs on 64-bit Windows 10 build 1909 or later. The chain is stored in the data folder at %appdata%\Argentum and grows with every block, so keep free space on that drive.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-system-requirements.md">Windows Argentum Wallet system requirements</a> list the minimum version and the disk needs of the first sync.

The <a href="https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-install-guide.md">all-platform Argentum Wallet install guide</a> keeps the macOS and Linux routes beside the Windows one.

## Check the file before you run it

Compare the file size and the SHA-256 value with the figures on the release page. The steps in <a href="https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md">verify the official Argentum Wallet download</a> show how to read the checksum in Windows.

## First launch on Windows

The status bar shows the height the node has validated and the peer count. A fresh install can show zero peers at first: the client looks up peers through DNS seeds and waits when the seeds return few addresses. If the count stays at zero, add peers in argentum.conf and restart the client.

The <a href="https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md">first sync time for Argentum Wallet</a> explains the hours the first run takes and how to tell progress from a stall.

## FAQ

### Where does the Windows client keep wallet.dat?

In wallet.dat inside %appdata%\Argentum. The same folder holds argentum.conf and the chain data.

### How do I know the setup worked?

The client window opens and the status bar shows a block height that climbs as validation runs. Copy wallet.dat to a second location only after the node reaches the network tip.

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

- [download Argentum Wallet for Windows](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-download-guide.md)
- [install Argentum Wallet on macOS](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-macos-install.md)
- [install Argentum Wallet on Linux](https://github.com/argentumcoin/argentum-wallet-setup/blob/HEAD/argentum-wallet-linux-install.md)
- [verify the official Argentum Wallet download](https://github.com/argentumcoin/argentum-wallet/blob/HEAD/argentum-wallet-official-download.md)
- [first Argentum Wallet sync time](https://github.com/argentumcoin/argentum-wallet-sync/blob/HEAD/argentum-wallet-first-sync-time.md)
