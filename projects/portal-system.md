# Portal System

## Overview

The Portal System is an event-driven cross-chain asset extraction and reconciliation framework for game economies. It allows players to convert in-game NFTs and tokens into on-chain assets through a permissioned bridge operator, with comprehensive failure recovery, batch optimization, and season-aware accounting. The system comprises on-chain contracts, event listeners, and a reconciliation API that together provide GMP-like mechanics without relying on external bridge protocols.

## Why Existing Solutions Were Insufficient

General-purpose bridges like LayerZero or Axelar are designed for trustless asset transfers between blockchains, not for game-to-chain extraction where the source state is an off-chain database. Game economies require custom business logic (first-buy bonuses, season tracking, payment reconciliation) that cannot be expressed in standard bridge contracts. Off-the-shelf solutions also lack the fine-grained access control needed to prevent economic exploits in game contexts where items have complex interdependencies.

## What Was Built

The system consists of three primary components:

- **Portal Contract**: On-chain deposit and withdrawal management with role-based access control
  - Multi-asset support (ERC20, ERC721, ERC1155, native ETH)
  - Batch extraction optimization (groups related NFTs into single transactions)
  - Administrator-initiated withdrawals for custodied assets
  - Emergency pause mechanism
  - Event emission for off-chain processing

- **Event Listener**: Monitors blockchain events and updates game database
  - Real-time deposit tracking
  - Withdrawal confirmation and reconciliation
  - Handles NFT-specific encoding schemes (uint256 ID packing)
  - Retry logic for failed database writes

- **Portal API**: Exposes extraction interface to game clients
  - Authentication and session validation
  - Multi-contract extraction grouping (reduces gas cost for related items)
  - Payment tracking with first-buy bonuses
  - Season-aware accounting and logging
  - Database transaction consistency

## Key Design Decisions

- **Permissioned bridge operator**: Game server controls withdrawal initiation, not players directly; prevents race conditions and double-spend attempts
- **Batch optimization**: NFTs from the same contract are grouped into single `safeBatchTransferFrom` calls
- **Complex NFT encoding**: Item IDs are packed into uint256 values with type and rarity flags; requires custom decoding logic
- **First-buy economic incentive**: Players receive bonus in-game currency on first extraction; encourages ecosystem participation
- **Season tracking**: All extractions logged with season context for later analytics and economic balancing
- **Event-driven reconciliation**: Database updates occur asynchronously via event listening, not inline with API calls
- **No automatic reorg handling**: The system is deployed on chains with rapid proof-of-stake finality, and the event listener enforces a configurable confirmation depth before processing

## Finality & Failure Considerations

The system operates on proof-of-stake chains (Polygon, BSC) where finality is probabilistic but rapid. The event listener waits for a configurable block confirmation depth before processing events, reducing reorg risk to near-zero under normal network conditions. If a reorg occurs after the database has been updated, the inconsistency must be manually reconciled: the event listener logs all processed transactions, allowing operators to identify affected records and correct them. For withdrawal failures (insufficient contract balance, reentrancy, etc.), the transaction reverts on-chain and the game database is not modified, maintaining consistency. Players can retry failed extractions without data loss.

## Access & Status

Code is private under commercial agreement with the game studio. The system is in production. I can provide:

- Live walkthrough of contract interactions and event flow
- Discussion of batch optimization logic and gas cost analysis
- API architecture and database consistency patterns
- Access to sanitized event listener logs showing reconciliation behavior
