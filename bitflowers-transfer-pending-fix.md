![bitFlowers transfer pending guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Transfer Pending or Stuck: What to Do Next

Check the network, wait the normal time and fix the common causes of a stuck send.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Update the wallet to the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> when an old version shows a stale transfer state.

The short answer: a pending transfer is waiting for the network to include it. Check the status in the wallet, wait the normal confirmation time, confirm the network and the address, then reinstall the current release when the app shows an old state. Most transfers clear on their own, and a send on the wrong network needs the receiving platform.

<!-- ARTICLE-BODY-BEGIN -->

## Check the transfer status first

Open the transfer list in the wallet and read the status and the time of the send. A transfer with a time stamp and a pending status is broadcasting normally. A transfer that never appears in the list was not sent, and the cause sits in the send screen or the internet connection.

## Wait the normal confirmation time

Each network has its own normal confirmation time, and busy hours slow it down. Leave the wallet open and check again after a while. A pending status during a busy hour is not a failure. The explanation of how fees and traffic set the speed sits in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md">which USDT network to use</a>.

## Check the network and the address

Compare the network on the transfer details with the network the receiver asked for. A USDT send on another network reaches a different address and never credits the account the receiver expected. When the network matches, compare the address again, as described in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a>.

## Fix a wallet that shows an old state

Close the wallet, restart the computer and open it again. When the transfer still shows as pending while the receiving side sees it as arrived, install the current release over the old version. The reinstall keeps your wallet and the steps sit in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md">bitFlowers wallet not working</a>.

## Contact the receiving platform or support

When the transfer details show the wrong network, open a ticket with the receiving platform and give the transaction details. When the wallet itself fails, open an issue on the official repository with the version, your system and the error text. The help route sits in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md">bitFlowers wallet help and support</a>.

The newest installer file for your computer is on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## FAQ

### Why is my transfer still pending?

The network confirms transfers in blocks, and busy hours delay the next block. Wait the normal time and check the status again.

### Can I cancel a pending transfer?

No. Once you confirm a send, the network includes it and the transfer is final. Wait for the confirmation.

### How long should a transfer take?

Standard confirmation time depends on the network you picked. A low traffic hour confirms faster than a busy one.

<!-- ARTICLE-BODY-END -->

## How to install bitFlowers

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe">bitFlowers-wallet-v2.0.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `46253a5b34eadccc90b5fdca46001a4bb32e76c7fe6e86f3521af4f984902822`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg">bitFlowers-wallet-v2.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `2d1930306e6890a7e5a3cd70ff0c0f7e331d1a2673c32c308ecdf61b279c8962`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip && unzip -o app.zip && chmod +x bitFlowers-wallet && ./bitFlowers-wallet
```

Manual install:
1. Download <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip">bitFlowers-wallet-v2.0.1-LinuxGui.zip</a>.
2. Extract the archive.
3. Run `bitFlowers-wallet`.

Check the download: run the command below and compare the result with `e276a8aefbcdc19973424f2fd9d4e18de4a676efebaf72043f06a4779d736bc9`.

```bash
sha256sum app.zip
```


## Related guides

[Which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md)
[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
[bitFlowers wallet not working](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-not-working.md)
[bitFlowers wallet help and support](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-help-support.md)
