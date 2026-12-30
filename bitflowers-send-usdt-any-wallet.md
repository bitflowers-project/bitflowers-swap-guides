![bitFlowers send USDT guide](assets/bitflowers-wallet-guide-article-banner.png)

# How to Send USDT from BitFlowers to Any Wallet

Pick the right USDT network, enter the address and confirm the send.

## Downloads - v2.0.1

<p align="center"><a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitFlowers-wallet-v2.0.1-windows.exe`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitFlowers-wallet-v2.0.1-macos.dmg`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitFlowers-wallet-v2.0.1-LinuxGui.zip`](https://github.com/bitflowers-project/bitFlowers/releases/latest/download/bitFlowers-wallet-v2.0.1-LinuxGui.zip) |


Send USDT from the current <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release</a> installed on your computer.

The short answer: open the wallet, choose USDT, pick the network the receiving wallet accepts, enter the address and the amount, and confirm after you check the details. The wallet shows the network fee before you confirm. A confirmed transfer is final, so send a small test amount the first time.

<!-- ARTICLE-BODY-BEGIN -->

## Choose the network the receiver accepts

Ask which network the receiving wallet accepts before you type anything. USDT exists on several networks, and the same coin on two networks lives at two different addresses. The wallet lists the supported networks; the choices are compared in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-usdt-network.md">which USDT network to use</a>.

## Enter the address and amount

Paste the receiving address and compare its first and last characters with the address the receiver gave you. Type the amount and read the network fee shown on the screen. A send to an exchange needs the network that the exchange lists for USDT deposits.

## Confirm the send and wait for the network

Read the confirmation screen: coin, network, address, amount and fee. Press confirm when all five are right. The transfer shows as pending until the network includes it, and the steps for a slow transfer sit in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md">check before you confirm a crypto send</a>.

## Swap to USDT first when you hold bitcoin

When your balance holds bitcoin and the receiver wants USDT, swap inside the wallet and send the result. The swap steps sit in <a href="https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md">swap BTC and USDT in bitFlowers</a>.

The newest file for your system is on the <a href="https://github.com/bitflowers-project/bitFlowers/releases/latest">bitFlowers wallet release page</a>.

## FAQ

### Can I send USDT to a bitcoin address?

No. A USDT transfer needs a USDT address on the network you picked. A bitcoin address uses a different format.

### What happens if I pick the wrong network?

The transfer reaches an address on the other network. Contact the receiving platform at once and give the transaction details.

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
[Swap BTC and USDT in bitFlowers](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-swap-btc-usdt.md)
[Check before you confirm a crypto send](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-confirm-before-send.md)
[bitFlowers transfer pending fix](https://github.com/bitflowers-project/bitflowers-swap-guides/blob/HEAD/bitflowers-transfer-pending-fix.md)
