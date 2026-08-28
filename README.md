# scripts-solana — SPL Token & MPL Core NFT (Week 1 Assignment)

Scripts for minting/transferring an SPL token and minting/updating an NFT using MPL Core, on Solana **devnet**.

## Setup

1. **Wallet** — place your devnet wallet keypair at the project root as `devnet-wallet.json` (a JSON array of numbers).
2. **Install dependencies**
   ```bash
   npm install
   npm install --save-dev @types/node ts-node typescript
   ```
3. **Image** — place your NFT image at the project root (or update the path in `src/nft/nft_image.ts`).

## Task 1 — Mint & transfer an SPL token

| Script | Command | What it does |
|---|---|---|
| `spl_init.ts` | `npm run spl:init` | Creates a new mint account |
| `spl_metadata.ts` | `npm run spl:metadata` | Attaches a name, symbol, and URI to the mint |
| `spl_mint.ts` | `npm run spl:mint` | Creates your associated token account (ATA) and mints tokens into it |
| `spl_transfer.ts` | `npm run spl:transfer` | Sends tokens to another wallet, ATA to ATA |

Run in order — each script logs addresses/signatures that get pasted into the next.

**Results (devnet):**
- Mint address: `JBxoTgtsPJ6CDotrLT2VJx55LhjV6H5L2J39m3juQEff`
  - Init tx: `24iZp61Kk2hLtddj59cHtQtBopvebxTBNbQnXgJz25RoB1osTDy7RLHFfqwVpXPeDq1hYTFj7ywfS4vHVq7tKz2G`
  - Metadata tx: `25xqFhe2pogSkc1NKweihPPDqu1ftVxGekrNAg9quBJu9ptW3XqPAAfGLUUydkBsQgCzuDQzLDeMeYoJQBRFspk4`
- Sender ATA: `Ej4BXxpeXWyF7tVoagaDq2BQ6DGZtPx95zhEWdZDnVBC`
  - Mint-to tx: `2bX7Hf1pAKWdutp5ZJuGuEZJ7b2ZRjkhRWPkuyTbaxWJtHGEv41N2QoCwhSuWVtFZVTh9BLS5JdNpif8JZJyWbPa`
- Recipient wallet: `2TS4PxhuBgkBrbzFnzvLxLcqcpTsJsf8r2SKifWfzeof`
  - Recipient ATA: `5AuFTNifrJEfpDLXXVisoUMbNKcZgfCbBG8USHbfnAEc`
  - Transfer tx: `2ZSijaA1MvqdTdbGeu59voNLQB7HB3sZgSpMEjtbSFXH1RX5VPvyffnkr9GDTECas7YXREu896DFCybA1drpCy4p`

## Task 2 & 3 — Mint an NFT (MPL Core) and update it as authority

Images and metadata are uploaded to Irys (decentralized storage); the NFT itself is minted with MPL Core.

| Script | Command | What it does |
|---|---|---|
| `nft_image.ts` | `npm run nft:image` | Uploads the image to Irys, logs the image URI |
| `nft_metadata.ts` | `npm run nft:metadata` | Builds and uploads the metadata JSON, logs the metadata URI |
| `nft_mint.ts` | `npm run nft:mint` | Mints the NFT on-chain using the metadata URI |
| `nft_update.ts` | `npm run nft:update` | Updates the NFT's name/metadata as update authority |

Run in order — paste each logged URI into the next script.

**Results (devnet):**
- NFT asset address: `9wYPRuPzMj3b5E4QHByrBfCFN25jJrVDSgz3EVuCdFk4`
  - Mint tx: `3XM4GJrGKyWRJAfKSifvgQoqkt5q83rPW7UYGprCrQawuUugotfNTL1dPyaKq5guhHrQQdB3p9TwstSzQ2yHtcA`
  - Update tx: `46EkFCAeS7w9MRYEew1BAcUoachYmT65sU2sJEVevNYL2pg1c5XceJEEEAhoafSekLXaQdf26NwNemawRRJDs1X8`

## Testing / proof of execution

This repo does not use a formal test framework (no Anchor program is deployed here); "tests" refer to each script executing successfully end-to-end against Solana devnet. Proof of execution:

- `/screenshots` — terminal output for every script (`spl:init`, `spl:metadata`, `spl:mint`, `spl:transfer`, `nft:image`, `nft:metadata`, `nft:mint`, `nft:update`), each showing a successful signature/address with no errors.
- `/screenshots` — Solana Explorer (devnet) confirmations for:
  - the SPL mint account and its metadata
  - the SPL transfer transaction (balance change between ATAs)
  - the NFT asset, showing the updated name and metadata

All transactions/addresses above can also be independently verified on [Solana Explorer](https://explorer.solana.com/) with the devnet cluster selected.

## Docs referenced

- [Solana token docs](https://spl.solana.com/token) — mint accounts, token accounts, and ATAs
- [Solana Kit](https://github.com/anza-xyz/kit) — the JS SDK used for building/sending transactions
- [Metaplex Token Metadata](https://developers.metaplex.com/token-metadata) — attaching metadata to SPL tokens
- [Metaplex Core](https://developers.metaplex.com/core) — the NFT standard used in the NFT scripts

## Extension challenge (optional, not implemented)

- Recreate the NFT-minting steps for a second asset
- Transfer NFT ownership between wallets
- Permanently burn the NFT and reclaim rent