# Coin Ownership Proof (SOC-COIN-v1)

Generate your proof of ownership on an offline device, then use an Ethereum wallet on a separate online device to submit it in two transactions.

## Files and Checksums

| File | Purpose | SHA-256 |
| --- | --- | --- |
| `offline-claim.html` | Open directly on an offline device to generate and export the anchor file (`1-anchor-*.json`) and encrypted proof (`2-reveal-*.json`). | `24cc48097349a63443264211b92184bbfb178513cfede01ce65aeebd1ea52cca` |
| `online-anchor.html` | Connect your Ethereum wallet and submit the anchor file first. Wait for the page to prompt you before submitting the encrypted proof. | `e121f043a328eef7cc3cd33461ebaef62b79f61bfbb0eb892a6769effbca2b43` |
| `verifier-profile.json` | Use the verifier’s public configuration to check the chain ID, contract address, and encryption public keys used by the production pages. | `25ba6a16699b84d096a2ca5e92e12053dbbfd9c354a52e3472f6621f0a5097c9` |

**Never enter your seed phrase or private keys on the online page.** Keep both exported files under their original names when transferring them to the online device.

## Open the Online Page

### Use the hosted version

Open <https://claim.unlost.money/online-anchor.html> in a browser with your wallet extension installed. No local server is required.

### Run a local copy

Opening `online-anchor.html` directly from disk may prevent your wallet extension from connecting. On your online device, run this command in the directory containing the file to start a local HTTP server with Python 3:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/online-anchor.html> in a browser with your wallet extension installed. Press `Ctrl+C` in the terminal to stop the server when you’re done.
