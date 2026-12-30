![bitFlowers confirm before send guide](assets/bitflowers-wallet-guide-article-banner.png)

# What to Check in bitFlowers Before You Confirm a Send

A five-point check that stops wrong addresses and wrong networks.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Install the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> so the confirmation screen carries the full details.

The short answer: before you press confirm, check five things: the coin, the address, the network, the amount and the fee. Compare the first and last characters of the address, and match the network to the receiving wallet. When one value looks wrong, go back one screen and correct it.

<!-- ARTICLE-BODY-BEGIN -->

## The five-point pre-send check

| Point | What to compare |
| --- | --- |
| Coin | The coin you picked against the coin the receiver expects |
| Address | The first and last characters against the address you were given |
| Network | The network shown against the network the receiver accepts |
| Amount | The amount against the sum you planned to send |
| Fee | The fee against the size of the send |

The confirm screen belongs to the official <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a>, and it repeats all five points on one page.

## Compare the address character by character

Read the first four and last four characters of the address aloud, then compare them with the message from the receiver. A mistyped address sends funds where nobody can reach them, and the full consequences sit in <a href="https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-wrong-address.md">sent to the wrong address</a>.

## Match the network to the receiving wallet

A USDT send needs the network the receiving wallet lists for deposits. Enter the address after you pick the network, so the wallet accepts the right format. The send flow with both choices is in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md">send USDT to any wallet</a>.

## Use a small test send for a new address

A small first send proves the address and the network before the main amount moves. Do the same on the first gift to a new recipient, then send the full amount once the test arrives.

## Check the fee and the total

Read the fee next to the amount: a fixed fee weighs heavily on a small send and lightly on a large one. When the fee looks wrong for the amount, change the size or the network before you confirm.

## After confirm: what pending means

A confirmed transfer shows as pending until the network includes it. The steps for a slow transfer sit in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md">transfer pending or stuck</a>.

## FAQ

### What happens after I confirm?

The wallet broadcasts the transfer, and the network includes it in the next blocks. The status changes from pending to confirmed.

### Can I undo a confirmed send?

No. A confirmed blockchain transfer is final, which is why the five checks come before the press.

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

[Sent to the wrong address](https://github.com/bitflowers-project/bitflowers-gift-guides/blob/HEAD/bitflowers-gift-wrong-address.md)
[Send USDT to any wallet](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-send-usdt-any-wallet.md)
[Transfer pending or stuck](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md)
[Which USDT network to use](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md)
