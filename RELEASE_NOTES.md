# Blockchain Upgrade Release Notes

This document follows the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) convention, adapted for a multi-network (Testnet/Mainnet) blockchain upgrade. Each release below corresponds to one Chain Version bump; entries are tagged **Added / Changed / Fixed / Security** per the standard. Dates use ISO 8601 (YYYY-MM-DD). The original tracking number (`#No.`) is kept for traceability back to source tickets.

## Overview

This upgrade cycle covers 13 changes spanning consensus/network stability, ledger performance, the smart contract (V8) engine, and one API change. 11 of the 13 have been progressively rolled out to **Testnet** (Chain 1.0.3 → 1.1.5) and consolidated into a single **Mainnet** release (Chain 1.0.3). The remaining 2 are still pending Testnet release.

## Action Required

- **Mainnet node operators:** upgrade to **Chain Version 1.0.3 (Ledger 2002)** — activated **2026-08-04**. This is the minimum supported version going forward.
- **Testnet node operators:** upgrade to **Chain Version 1.1.5 (Ledger 1014)** — the latest activated Testnet version, as of **2026-07-24**.
- **Smart contract authors:** review the Security entry below (#11) — the V8 engine's global `intl` and `Function` constructor are removed as of the latest gated Testnet version; contracts relying on either will fail to compile/execute.

## Upgrade Schedule

### Testnet

| Chain Version | Ledger Version | Upgrade Date |
|----------------|-----------------|---------------|
| 1.0.3 | 1002 | 2025-10-24 |
| 1.0.5 | 1004 | 2025-10-27 |
| 1.0.6 | 1005 | 2025-10-30 |
| 1.0.7 | 1006 | 2025-11-03 |
| 1.0.8 | 1007 | 2025-11-04 |
| 1.0.9 | 1008 | 2025-11-10 |
| 1.1.0 | 1009 | 2025-12-16 |
| 1.1.2 | 1011 | 2025-12-18 |
| 1.1.3 | 1012 | 2026-03-03 |
| 1.1.4 | 1013 | 2026-04-23 |
| 1.1.5 | 1014 | 2026-07-24 |

### Mainnet

| Chain Version | Ledger Version | Upgrade Date |
|----------------|-----------------|---------------|
| 1.0.3 | 2002 | 2026-08-04 |

_Mainnet 1.0.3 consolidates all Testnet changes through 1.1.5 (#1–#11 below). #12 and #13 are not yet on either network._

## Changelog

### [Unreleased]

#### Added
- **#12** — Add `Create2` built-in function in smart contract
  _PIC: Blockchain Team_
- **#13** — ZIP-4844 blob support
  _PIC: Blockchain Team_

---

### Testnet [1.1.5] (Ledger 1014) — 2026-07-24

#### Security
- **#11** — Harden the V8 smart contract engine:
  - Global `intl` removed from V8 engine
  - Native `Function` constructor removed from V8 engine
  - All locale-sensitive prototype methods overridden to `undefined`
  - Effective only in the latest gated version

  _PIC: Bubi_

### Testnet [1.1.4] (Ledger 1013) — 2026-04-23

#### Added
- **#10** — Extend smart contract capabilities:
  - int64/int256 safe op support
  - Bitwise op support
  - Dilithium3 support for PQC (Post-Quantum Cryptography)

  _PIC: Blockchain Team_

### Testnet [1.1.3] (Ledger 1012) — 2026-03-03

#### Changed
- **#9** — Remove metadata from `/getAccount` API

  _PIC: Bubi_

### Testnet [1.1.2] (Ledger 1011) — 2025-12-18

#### Fixed
- **#8** — Fixed initialization error during contract query (recompile)

  _PIC: Bubi_

### Testnet [1.1.0] (Ledger 1009) — 2025-12-16

#### Fixed
- **#7** — Fixed initialization error during contract query

  _PIC: Bubi_

### Testnet [1.0.9] (Ledger 1008) — 2025-11-10

#### Changed
- **#6** — Adjust smart contract call handling:
  - Modify the usage method of the V8 engine
  - Adjust the calling logic of `CallContract`

  _PIC: Bubi_

### Testnet [1.0.8] (Ledger 1007) — 2025-11-04

#### Fixed
- **#5** — Restore mutex lock operations for block execution during synchronization and during consensus

  _PIC: Bubi_

### Testnet [1.0.7] (Ledger 1006) — 2025-11-03

#### Changed
- **#4** — Improve ledger sync and DB access performance:
  - Introduce `AccountFrm::LoadAccountFromDb` for direct DB access without locks
  - Replace timer-based ledger sync with dedicated thread and queue processing
  - Add transaction resend mechanism to improve network propagation
  - Remove read locks from web server query operation

  _PIC: Bubi_

### Testnet [1.0.6] (Ledger 1005) — 2025-10-30

#### Changed
- **#3** — Improve transaction cache lifecycle:
  - Ensure cached data deleted after block synchronized
  - Scheduled cleanup on TX cache every 5 min
  - Added debug log when failed to send byte msg

  _PIC: Bubi_

### Testnet [1.0.5] (Ledger 1004) — 2025-10-27

#### Changed
- **#2** — Tune consensus timing:
  - Reduce the propose timeout of the leader node and increase the check timeout of the verification node
  - Increase log output
  - Adjust the timeout settings

  _PIC: Bubi_

### Testnet [1.0.3] (Ledger 1002) — 2025-10-24

#### Changed
- **#1** — Tune transaction queue limits:
  - Increased `QUEUE_TRANSACTION_TIMEOUT` to 24 hours
  - Increased `queue_limit` to 300000 (config)
  - Increased `queue_per_account_txs_limit` to 64000 (config)

  _PIC: Blockchain Team_

---

### Mainnet [1.0.3] (Ledger 2002) — 2026-08-04

Consolidates Testnet #1–#11 above (Chain 1.0.3 → 1.1.5). See each entry's description for full detail.

#### Added
- #10 — Smart contract int64/int256, bitwise op, and Dilithium3 (PQC) support

#### Changed
- #1 — Transaction queue limit tuning
- #2 — Consensus timeout tuning
- #3 — Transaction cache lifecycle improvements
- #4 — Ledger sync and DB access performance improvements
- #6 — V8 engine / `CallContract` calling logic adjustment
- #9 — `/getAccount` API metadata removed

#### Fixed
- #5 — Restored mutex lock operations for block execution
- #7 — Contract query initialization error
- #8 — Contract query initialization error (recompile)

#### Security
- #11 — V8 engine hardening (`intl` and `Function` constructor removed, locale-sensitive prototypes disabled)
