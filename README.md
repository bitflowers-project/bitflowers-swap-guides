![bitFlowers BTC and USDT swap guides](assets/bitflowers-wallet-gift-swap-download-hub-banner.png)

# bitFlowers Swap Guides: BTC and USDT on Desktop

Guides for the built-in BTC and USDT swap, USDT networks, fees, limits, slippage and pending transfers in bitFlowers Wallet.

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


> Every swap guide here starts from the official bitFlowers wallet release of the bitflowers-project account.

## What the bitFlowers swap guides cover

This repository collects the guides for the built-in swap between Bitcoin and USDT in bitFlowers Wallet, and for sending USDT to any wallet. The swap runs inside the desktop wallet: choose the coin you hold, choose the coin you want, enter the amount and read the rate and the fee before you confirm. The new balance appears in the same wallet, ready to send to any address. The guides answer the practical questions: how the swap steps work, how the fee and the rate are set, how timing and slippage change the final amount, which USDT network to pick, what limits and identity checks apply, whether the swap is safe, what to check before a send and what a pending transfer means. Each guide starts with the short answer, then the steps, then the next action. The first fix for any swap or transfer fault is the current release, because the latest rate display and confirmation screen live in that build. The swap screen also shows the coin pair, the amount and the network before you press confirm, so you can compare the final balance with your plan. A USDT send after a swap or a gift claim follows the same confirmation screen, and the guides cover each step in order.

## Guides in this repository

### Swapping BTC and USDT

- [How to Swap BTC and USDT in bitFlowers](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md): Follow the swap screen from the coin pair to the confirmed balance.
- [bitFlowers Swap Fees and Rates Explained](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-fees.md): Read how the fee and the rate combine before you confirm a swap.
- [Slippage and Timing in a bitFlowers Swap](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-slippage.md): Understand how a moving rate changes the final amount you receive.
- [bitFlowers Swap Limits and Identity Checks](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md): Check the limits and the identity level that apply to each coin pair.
- [Is the bitFlowers Swap Safe?](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-safe.md): Read the safety position and the checks behind the built-in swap.

### Sending USDT and confirming a transfer

- [Which USDT Network Should You Use?](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md): Pick a network that the receiving wallet accepts before you send.
- [How to Send USDT from bitFlowers to Any Wallet](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md): Send the USDT balance to any address after the swap or a gift claim.
- [What to Check Before You Confirm a Send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md): Read the network, the recipient and the amount on the confirmation screen.
- [Transfer Pending or Stuck: What to Do Next](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md): Find the cause of a pending transfer and the next step for each case.

## Common swap and transfer problems and the first fix

The first fix for any swap or transfer fault is the current release on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">official bitFlowers release page</a>. Install it over the old version, restart the wallet and open the guide for the symptom. Each row points to the guide with the full sequence, the checks to make and the next action when the first fix does not clear the fault.

| Symptom | First fix |
| --- | --- |
| Transfer stays pending or stuck | Check the coin and network in [bitFlowers transfer pending fix](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md). |
| USDT does not arrive in the other wallet | Check the network choice in [which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md). |
| Swap amount differs from the quote | Read [crypto swap slippage](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-slippage.md). |
| Swap blocked by a limit | Check [bitFlowers swap limits](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-limits.md). |
| Send to the wrong address | Read [crypto sent to the wrong address](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-wrong-address.md). |

## Questions people ask

### Can I swap without sending a gift?

Yes. The swap is a wallet feature on its own, separate from gifting. Open the swap screen, pick the pair, enter the amount and confirm when the rate and the fee look right, as shown in [how to swap BTC and USDT in bitFlowers](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md).

### Which USDT network should I pick?

Pick the network that the receiving wallet accepts, and check the network name on both sides before you confirm. The choice is explained in [which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md).

### Does a moving rate change my swap amount?

The rate shown at confirmation is the rate the swap uses, and a moving market can shift the final amount a little. The guide in [slippage and timing in a bitFlowers swap](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-slippage.md) explains how timing affects the result.

### What happens if a transfer is stuck?

A pending transfer usually comes from a network choice that the receiving wallet does not accept or from a busy network. The step-by-step check sits in [transfer pending or stuck fix](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md).

## About and license

The bitFlowers Wallet source code, the releases and the issue tracker live in the [bitFlowers repository](https://github.com/bitflowers-project/bitFlowers), part of the bitflowers-project account. The project is open source, and the terms sit in the LICENSE file linked above. More guides sit in [bitflowers-wallet-guides](https://github.com/bitflowers-project/bitflowers-wallet-guides) and [bitflowers-gift-guides](https://github.com/bitflowers-project/bitflowers-gift-guides).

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

