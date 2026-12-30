![bitFlowers BTC USDT swap guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Swap BTC and USDT in BitFlowers

Swap between Bitcoin and USDT inside the official wallet and send to any address.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Use the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> to get the swap with the latest rate and fee display.

The short answer: open bitFlowers Wallet, choose the swap option, pick the coin you hold and the coin you want, enter the amount and confirm. The wallet shows the rate and the fee before you confirm. The new balance appears in the same wallet, ready to send to any address.

<!-- ARTICLE-BODY-BEGIN -->

## Choose the coin pair and read the rate

Open the swap screen and pick the pair: Bitcoin to USDT or USDT to Bitcoin. Type the amount, then read the rate and the fee together. The screen shows both numbers before you commit, so you can compare the final amount with your plan. The swap screen on the release page sits at <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## Confirm the swap

Press confirm once the amount, the rate and the fee look right. The swap runs inside the wallet, and the new balance appears when it completes. When the rate moves while the swap runs, the final amount follows the market, as explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-slippage.md">slippage and timing in a bitFlowers swap</a>.

## Send the result to any wallet

After the swap, the new coin sits in your balance with a Send button. Pick the network for USDT, enter the receiving address and confirm. A confirmed transfer is final, so read the confirmation screen once more. The steps are in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md">send USDT from bitFlowers to any wallet</a>.

## Limits, rates and timing

Any limit on the pair shows before you confirm, and an identity check applies above the stated level. The fee structure is explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md">bitFlowers swap fees and rates</a>.

The network choice for USDT is covered in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md">which USDT network to use</a>.

## FAQ

### Can I swap without sending a gift?

Yes. The swap is a wallet feature on its own, separate from gifting.

### Is the quoted rate fixed when I confirm?

The rate shown at confirmation is the rate the swap uses. A moving market can shift the final amount a little, which is what slippage describes.

### Which coin should I hold for a gift?

Bitcoin and USDT both work for gifts. Pick the coin the recipient can use with the least friction.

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

[bitFlowers swap fees and rates](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md)
[Slippage and timing in a bitFlowers swap](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-slippage.md)
[Which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md)
[Send USDT from bitFlowers to any wallet](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md)
