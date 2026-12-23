# Q702 — Getting Started & Configuration

## Requirements
- Node.js and npm.
- Dependencies declared in the root `package.json`.

## Install and compile
From the repository root:

```bash
npm ci --ignore-scripts
npm run compile
```

Truffle resolves the lockfile-pinned Solidity 0.8.9 compiler locally.

## Run the contract tests
Run the suite with no wallet, public network, or separate service:

```bash
npm test
```

The test file currently covers contract name/symbol, minting and token URI, balance, transfer, and owner pause/unpause behavior.

## Configuration and deployment boundary
The active Truffle configuration contains a local development network. Infura/HDWalletProvider and Truffle Dashboard examples are comments only. No public deployment network or deployment procedure is currently configured.

Do not connect a funded wallet, expose a mnemonic/private key, or deploy to a public chain as part of local setup.
