> [!NOTE] > **Agent working memory:** Read [`.agents/README.md`](.agents/README.md) before
> non-trivial work and keep it current as the work changes. It holds private working
> state; it does not replace the project's designated shared sources of truth.
>
> <p align="right">v2</p>

# AGENTS.md — Ultra Sound Music

Canonical instructions for agents working in this repo. Keep this file stable and concise.

## Project

Ultra Sound Music is a Solana dApp for NFT musicians, starting with the Jam Bots drop. The intended launch loop is: bots exist -> friends bid -> winners own -> owners play sounds / see stats / form bands.

The frontend is mostly reusable. The old on-chain layer targets deprecated Metaplex v1 programs and must be replaced rather than revived.

## Working Rules

- **Pre-production — no back-compat burden.** Nothing is deployed yet (no mainnet; the auction
  program isn't on devnet either), so refactor freely: no compatibility shims, deprecation cycles,
  or data migrations — make the clean change directly. Preserving the `USMAuctionData` shape is an
  effort-saver (keeps UI churn small), not a compatibility rule. This freedom ends at deploy: once
  the program ships to devnet — and hard-stop at mainnet — on-chain account/IDL layout changes
  become real migrations.

## Repo Layout

- `apps/web` — main React 18 dApp / auction site.
- `apps/docs` — Docusaurus docs site.
- `apps/guillermo`, `apps/sandbox` — secondary or experimental apps.
- `apps/spikes` — standalone, dependency-free Node proof-of-concept mini-projects (each has its own
  `package.json`; not Nx-registered projects). `apps/spikes/sound-jam` is the completed sound-level
  jam transport proof; `apps/spikes/band-jam` is the active artist-aware iteration (trait-driven
  resolver).
- `libs/sol-client` — on-chain client layer. The Core/custom-auction adapter
  (`Auction/auctionAdapter.ts`, exporting `getAuction`) is the live read path. The old
  Metaplex-v1 `Auction/getAuction.ts` file is now only a compatibility re-export for shared types.
- `programs/usm-auction` — custom Anchor auction program (Rust) for Metaplex Core NFTs, plus its
  TypeScript test suite. Source of truth for the on-chain account layout the adapter mirrors.
- `libs/app-state` — web3 + UI app state.
- `libs/store` — Redux store.
- `libs/audio-player` — Web Audio playback.
- `libs/assets`, `libs/content`, `libs/ui`, `libs/components`, `libs/styles`, `libs/config`,
  `libs/services`, `libs/arweave`, `libs/util` — shared app libraries.

## Build / Run

- Use Node from `.nvmrc` (`v16.13.0`) unless intentionally updating the toolchain. Verified
  working 2026-06; no toolchain bump needed.
- Package manager: vendored Yarn 3.1.1 (`.yarn/releases`), bootstrapped via `corepack enable`;
  then `yarn install`.
- Serve web app: `npx nx serve web` -> http://localhost:4200.
- Auctions are gated behind `LFG=TRUE` in `apps/web/.env`.
- Tests: `nx test <project>`. E2E: Cypress.

### Auction program (Anchor)

The custom program lives in `programs/usm-auction` (Anchor 0.32, Solana 4.0.2, mpl-core 0.12).
Plain `anchor build` can fail: the default `cargo-build-sbf` ships a Cargo too old for an
`edition2024` transitive dep. Build/test with the pinned toolchain at the head of PATH:

```
SOLANA_4=~/.local/share/solana/install/releases/stable-549805f3e85f345c9df98d59759691443eef57aa/solana-release/bin
PATH="$SOLANA_4:$HOME/.avm/bin:$HOME/.cargo/bin:$PATH" anchor build   # or: anchor test
```

- `anchor test` runs the full lifecycle suite (`tests/usm_auction.ts`) on a local validator with the
  Core program loaded from `target/core.so`.
- `cargo check` (host cargo) type-checks the program quickly without the SBF toolchain.
- Regenerate the IDL with `anchor idl build -o <file>` (host cargo works), then keep the committed
  copies in `libs/sol-client/src/Auction/` (`usm_auction_idl.json`, `usm_auction_types.ts`) in sync.
- Fallback if `anchor build`/`anchor test` still hit the `edition2024` error even with the pinned
  PATH above: `blake3` is pinned to `1.6.1` in `Cargo.lock` (newer blake3 pulls in an
  edition2024 `crypto-common`) — build directly with
  `cargo +1.89.0-sbpf-solana-v1.53 build --release --target sbpf-solana-solana` from
  `programs/usm-auction/`, then copy `target/sbpf-solana-solana/release/usm_auction.so` to
  `target/deploy/usm_auction.so`.

## Hard Constraints

- Do not revive the old Metaplex v1 Auction/Admin/Dao stack in `libs/sol-client`.
- Mint new bots using the current Metaplex Core standard unless the spec changes.
- Preserve the `USMAuctionData` shape in `libs/sol-client/src/Auction/getAuction.ts` when
  replacing auction plumbing, so existing UI changes stay small.
- The adapter (`libs/sol-client/src/Auction/auctionAdapter.ts`) hand-mirrors the program's account
  byte layout (`programs/usm-auction/.../state.rs`). If you change the on-chain layout, update the
  adapter offsets and regenerate the IDL in lockstep — they drift silently.
- Anything touching real SOL is devnet-first and requires review before mainnet.
