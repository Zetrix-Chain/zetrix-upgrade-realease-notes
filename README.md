# Zetrix Upgrade Release Notes

This repo tracks Chain Version upgrades for the Zetrix blockchain across **Testnet** and **Mainnet**, in [`RELEASE_NOTES.md`](RELEASE_NOTES.md).

## What's in RELEASE_NOTES.md

- **Overview** — current upgrade cycle at a glance: how many changes, which networks they've shipped to, and which are still pending.
- **Action Required** — the checklist for node operators and smart contract authors: minimum versions to run, and any breaking changes to watch for.
- **Upgrade Schedule** — a table of every Chain Version → Ledger Version → activation date, per network.
- **Changelog** — the full per-version history, newest first, grouped [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)-style into `Added` / `Changed` / `Fixed` / `Security`. Each entry keeps its original tracking number (`#No.`) for traceability back to source tickets, plus the responsible team (`PIC`).

Testnet and Mainnet releases are listed separately since they don't always ship the same set of changes — entries note when a Testnet change has also been promoted to Mainnet.

## Current status (as of latest update)

| Network | Chain Version | Ledger Version | Activated |
|---|---|---|---|
| Mainnet | 1.0.3 | 2002 | 2026-08-04 |
| Testnet | 1.1.5 | 1014 | 2026-07-24 |

Mainnet 1.0.3 currently includes only **#1** (transaction queue limits) and **#11** (V8 engine hardening) from the Testnet line; #2–#10 remain Testnet-only pending promotion.

## Updating this document

Edit `RELEASE_NOTES.md` directly, following the existing format: one section per Chain Version release, tagged with the network, Ledger Version, and activation date, and changes categorized under `Added` / `Changed` / `Fixed` / `Security`.
