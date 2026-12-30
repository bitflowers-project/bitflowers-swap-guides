![bitFlowers swap safety guide](assets/bitflowers-wallet-guide-article-banner.png)

# Is the BitFlowers Swap Safe?

What protects a swap in the wallet, and what you check yourself.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Start the swap from the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> on the bitflowers-project account.

The short answer: the swap runs inside the official bitFlowers desktop wallet, and the rate, the fee and any limit show before you confirm. The wallet is open source and every release carries a SHA-256 checksum, so you can verify the build. Your own checks are simple: download from the official repository, read the confirmation screen and keep your recovery words offline.

<!-- ARTICLE-BODY-BEGIN -->

## The swap runs inside your own wallet

The swap happens in the same app that holds your keys, so no account and no custody step sit in between. The coins stay in your wallet before and after the conversion. The wider safety picture of the wallet sits in <a href="https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md">bitFlowers wallet safety review</a>.

## What the confirmation screen shows

Before you confirm a swap, read the pair, the amount you give, the rate, the fee and the amount you receive. Those five values describe the whole swap, and you decide from the numbers you see. When one value looks wrong, close the screen and open it again.

## Verify the build before the first swap

Download the file only from the official repository and compare its SHA-256 value with the release table. The checksum steps are in the install section below, and the current files sit on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## Limits, checks and your part

An identity check appears only above the stated level, and the screen shows it before you confirm. The rules are explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md">bitFlowers swap limits and identity checks</a>.

Your part is short: read the confirmation screen, keep the recovery words on paper and treat any promise of guaranteed profit from a swap as a scam. The steps for a swap are in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md">swap BTC and USDT in bitFlowers</a>.

## FAQ

### Does the swap hold my funds on a server?

No. The swap runs inside your desktop wallet, and the coins stay in your own wallet.

### Is the swap rate guaranteed?

The rate shown at confirmation is the rate the swap uses. The market can move a little while the swap runs, which is what slippage describes.

### Can someone help me swap through a remote session?

No. Nobody from the project asks for remote access to your computer, your recovery words or your password.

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

[bitFlowers wallet safety review](https://github.com/bitflowers-project/bitflowers-wallet-guides/blob/HEAD/bitflowers-wallet-review-safety.md)
[bitFlowers swap limits and identity checks](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md)
[Swap BTC and USDT in bitFlowers](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md)
[bitFlowers swap fees and rates](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md)
