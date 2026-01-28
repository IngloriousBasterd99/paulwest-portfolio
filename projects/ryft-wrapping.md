# Ryft Token Wrapping

## Overview

The Ryft token wrapping system converts ERC20 tokens into ERC1155 NFTs, enabling secondary market trading of fixed-denomination token bundles. A factory pattern allows permissionless deployment of new wrapping contracts with configurable fee structures, duplicate prevention, and platform fee collection. The system includes a novel `noWrappeddRYFTs` modifier that disables certain owner functions while wrapped NFTs exist, preventing economic attacks.

## Why Existing Solutions Were Insufficient

Standard ERC20 tokens are fungible and lack the composability of NFTs. Secondary markets like OpenSea are optimized for NFTs, not raw tokens. Wrapping ERC20s into ERC1155s allows them to be traded with existing NFT infrastructure. Existing wrapping solutions (like WETH) are one-to-one and do not support configurable denominations, fee structures, or factory-based deployment. The Ryft system needed permissionless deployment with platform fee collection, duplicate prevention to avoid liquidity fragmentation, and economic safeguards to prevent owner manipulation of active wrapped positions.

## What Was Built

The system consists of two primary contracts:

- **dRYFT Wrapping Contract**: Converts ERC20 into ERC1155 NFTs
  - Configurable wrap/unwrap fee rates (percentage of token amount)
  - Native ETH wrap/unwrap fees (separate from token fees)
  - Transfer tax on wrapped NFT transfers
  - `noWrappeddRYFTs` modifier: Disables owner functions if any wrapped NFTs exist
  - Platform fee collection for sustainability

- **dRYFT Factory**: Permissionless deployment of wrapping contracts
  - Per-deployment configuration (wrap amount, fee rates, tax rates)
  - Duplicate prevention (checks for existing wrapped token deployments)
  - Creation fee collection
  - Per-token fee collection to platform
  - Owner registry for deployed contracts

## Key Design Decisions

- **ERC1155 over ERC721**: Allows multiple users to hold identical wrapped positions without separate token IDs
- **Fixed denomination per deployment**: Each wrapping contract specifies a fixed `tokenWrapAmount` (e.g., 1000 tokens per NFT); simplifies pricing and reduces fragmentation
- **Separate token and ETH fees**: Wrap/unwrap can charge both ERC20 fees (taken from wrapped amount) and native ETH fees (paid by user); provides dual revenue streams
- **Transfer tax on NFTs**: Discourages speculative flipping; tax collected by contract owner
- **`noWrappeddRYFTs` modifier**: Prevents owner from changing fee rates or other economic parameters while users hold wrapped positions; eliminates rug risk
- **Duplicate prevention in factory**: Before deploying a new wrapping contract, factory checks if one already exists for the target token; prevents liquidity fragmentation
- **Platform fee model**: Factory collects creation fees and per-token fees, ensuring long-term sustainability without relying on owner revenue share

## Finality & Failure Considerations

Wrap and unwrap operations are atomic: the ERC20 transfer, NFT mint/burn, and fee collection occur in a single transaction. If any step fails (insufficient allowance, contract balance, etc.), the entire transaction reverts and no partial state exists. The system operates on proof-of-stake chains where finality is achieved after a small number of confirmations. Users initiating wraps or unwraps should wait for finality before considering the operation complete, especially for large amounts. The factory's duplicate prevention relies on on-chain state; if two factory deployments occur in the same block targeting the same token, both may succeed. This edge case is unlikely but possible; operators should monitor factory events and coordinate with deployers if duplicate prevention is critical.

## Access & Status

Code is private under commercial agreement with Ryft. The system is deployed on Base and Ethereum. I can provide:

- Architecture walkthrough covering factory pattern and economic safeguards
- Discussion of `noWrappeddRYFTs` modifier and owner permission model
- Fee structure design rationale and revenue model
- Limited repository access subject to NDA approval
