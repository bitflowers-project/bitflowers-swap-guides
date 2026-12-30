![bitFlowers swap limits guide](assets/bitflowers-wallet-guide-article-banner.png)

# bitFlowers Swap Limits and Identity Checks

What limits apply to a swap and when an identity check appears.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


The current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> shows limits and any identity check before you confirm a swap.

The short answer: the swap screen shows any limit and any identity check before you confirm. Limits apply per coin and per network. An identity check appears above a stated level, and below that level a swap runs inside the wallet with no extra steps.

<!-- ARTICLE-BODY-BEGIN -->

## Limits per coin and per network

Each side of the swap carries its own limit, because Bitcoin and USDT move on different networks. The screen shows the limit for the pair you selected and the network you picked. When an amount sits above the limit, lower the amount or pick another network.

The pair and its networks are described in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md">swap BTC and USDT in bitFlowers</a>.

## When an identity check applies

A swap above the stated level asks for an identity check before it continues. The screen names the check and the level before you enter anything. A claim or a gift never asks for an identity check, because the recipient wallet is self-custody.

## Read the limit before you confirm

Read the coin, the network, the amount and the limit on one screen before you press confirm. When a check is needed, the screen shows how to complete it and the swap resumes after it passes. The safety side of the feature sits in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-safe.md">is the bitFlowers swap safe</a>.

## Limits on gifts are different

Gift limits come from the amount and the network fee rather than from an identity check. A small gift pays the same fixed fee as a large one, and the full cost picture is in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md">how much a bitFlowers gift costs to send</a>.

The network choice affects both swaps and sends, as explained in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md">which USDT network to use</a>.

## Check the release for a limit change

Limits can change with a new version of the wallet. Read the notes on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a> after an update, then check the swap screen again.

## FAQ

### Do I need an identity check to claim a gift?

No. The claim page creates a self-custody wallet for the recipient and asks for no identity documents.

### Do I need an identity check for every swap?

No. The screen shows a check only when the amount sits above the stated level.

### Can the limit change between coins?

Yes. Each pair carries its own limit, and the screen shows the one that applies to your selection.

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

[Swap BTC and USDT in bitFlowers](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md)
[Is the bitFlowers swap safe](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-safe.md)
[How much a bitFlowers gift costs to send](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-fees.md)
[Which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md)
