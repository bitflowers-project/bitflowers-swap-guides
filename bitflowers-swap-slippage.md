![bitFlowers swap slippage guide](assets/bitflowers-wallet-guide-article-banner.png)

# Slippage and Timing in a BitFlowers Swap

Why the final amount can move a little, and how to keep the move small.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Update to the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> so the swap screen shows the rate handling of the newest version.

The short answer: slippage is the small difference between the rate you see and the rate at the moment the swap completes. Rates move while a swap is in progress, so the final amount can differ slightly from the quote. Swap in a calm market, read the rate and confirm once.

<!-- ARTICLE-BODY-BEGIN -->

## What slippage means in plain words

A rate is a snapshot. Between the snapshot on your screen and the moment the swap completes, buyers and sellers move the market, so the final amount lands a little above or below the quote. A quiet market moves a little; a fast market moves more. That small difference is slippage.

## Why timing changes the final amount

Swaps during a sharp market move see the widest gap between quote and result. Swaps during a calm hour see a narrow gap. The wallet shows you the quote before you confirm, so you hold the timing decision in your hand. The fee side of the same screen is explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md">bitFlowers swap fees and rates</a>.

## Keep slippage small with three steps

Swap a modest amount first to see how the pair behaves, avoid moments of fast market moves and confirm the swap once instead of repeating small swaps back and forth. Each swap carries its own fee, so one clear swap costs less than several rushed ones.

The full order of screens and the confirmation step are in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md">swap BTC and USDT in bitFlowers</a>.

## When to wait instead of swapping

When the quoted amount looks far from the amount you planned, close the screen and return later. Nothing forces a swap at a bad moment, and your balance stays in the coin you hold until you confirm.

## When a swap stays pending

A swap that runs longer than expected shows as pending. The steps for that state sit in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md">transfer pending or stuck</a>.

The newest app file for your platform is on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## FAQ

### Is slippage a fee?

No. The fee is a stated charge shown before confirm. Slippage is the market movement between the quote and the result.

### Can I set a fixed rate for a swap?

The wallet quotes the rate at confirmation and runs the swap from that quote. You choose when to confirm.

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
[Swap BTC and USDT in bitFlowers](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md)
[Transfer pending or stuck](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md)
[bitFlowers swap limits and identity checks](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md)
