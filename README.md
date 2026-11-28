# x402 Testnet (Sample Payment)

**No real money.** The Base Sepolia test network is used.

## Setup (once)

1. Node.js 20+ must be installed: `node -v`
2. In this folder: `npm install`
3. Generate a test wallet: `node make-wallet.js`
4. Paste the resulting **Buyer (agent)** address into https://faucet.circle.com, select **Base Sepolia** as the network, and claim test USDC.

## Running (for recording)

- **Terminal 1:** `node server.js`
- **Terminal 2:** `node client.js`

The sequence you will see on screen:

1. `402 Payment Required` (request without payment)
2. `200 OK` + data (request with payment)
3. Receipt + basescan link (shows the transaction on-chain)

## Warnings

- **NEVER** display the `.env` file on screen, and never share it with anyone.
- Do not send real money to these keys.
