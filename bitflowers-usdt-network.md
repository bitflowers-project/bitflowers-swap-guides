![bitFlowers USDT network guide](assets/bitflowers-wallet-guide-article-banner.png)

# Which bitFlowers USDT Network Should You Use?

Match the USDT network to the receiving wallet and check the fee before you send.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


The current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> lists the supported USDT networks on the send screen.

The short answer: USDT exists on more than one network. Choose the network the receiving wallet accepts, then read the fee the wallet shows on the confirmation screen. The same coin on the wrong network reaches a different address, and a confirmed transfer cannot be reversed.

<!-- ARTICLE-BODY-BEGIN -->

## Find the network the receiver accepts

Ask the receiver, or read the deposit page of their wallet or exchange, for the exact network name. The sending screen lists the supported networks and the matching address format. When the receiver has no preference, a network with a low fee suits small amounts.

## Compare network fees before you send

Each network charges its own fee. The send screen shows the current fee for the network you picked before you confirm, so switch networks and compare. The fee is explained with a worked example in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md">bitFlowers swap fees and rates</a>.

## Match the network to the address format

Two networks can carry USDT and still use different address formats. Enter the address after you pick the network, and check that the wallet accepts the address without an error. A send across the wrong pair reaches an address nobody controls.

The full send flow with the address and network fields is in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md">send USDT from bitFlowers to any wallet</a>.

## Check the network on the confirmation screen

Read the network line on the confirmation screen once more before you press confirm. The screen repeats the network, the address, the amount and the fee. The full pre-send check list with all five points sits in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a>.

## Limits that depend on the network

A swap limit applies per coin and per network, and the screen shows it before you confirm. The limit rules sit in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md">bitFlowers swap limits and identity checks</a>.

The newest file for your platform is on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## FAQ

### Does the network change the fee?

Yes. Each network sets its own fee, and the send screen shows the current number for the network you picked.

### Which network is best for a small gift?

Pick the network the receiver accepts with the lowest fee shown on the send screen.

### Can the receiver claim a gift on any USDT network?

A gift is sent in Bitcoin or USDT from the wallet. For USDT, pick the network the recipient wallet accepts.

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

[Send USDT from bitFlowers to any wallet](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md)
[bitFlowers swap fees and rates](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md)
[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
[bitFlowers swap limits and identity checks](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md)
