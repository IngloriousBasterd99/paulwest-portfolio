# Guardian System

## Overview

The Guardian system is a reusable multi-signature authorization primitive for Solidity contracts. It provides threshold-based approval mechanisms with built-in deadlock prevention, request lifecycle management, and separation of submission and approval roles. Published as an npm package (`@GlobalGoldFinance/guardian-contracts`), it serves as foundational infrastructure for any system requiring multi-party governance without relying on external multisig wallets. Guardian is intended as an authorization primitive rather than a wallet replacement, allowing domain-specific governance to be expressed directly in contract logic.

## Why Existing Solutions Were Insufficient

Standard multisig wallets like Gnosis Safe operate at the transaction level and require off-chain coordination. For complex protocols requiring fine-grained authorization over specific contract functions, external multisigs introduce friction: they cannot enforce domain-specific invariants, they lack context-aware thresholds, and they cannot be embedded directly into contract logic. Purpose-built governance contracts like OpenZeppelin's Governor are designed for token-weighted voting, not guardian-based approval of operational requests. Domain-specific systems need per-action thresholds, submission permission controls (Owner-only, Guardian-only, or Either), and the ability to break system invariants only under multi-party consensus.

## What Was Built

The system consists of a base `Guardian` contract and integration utilities:

- **Request Queue**: Sequential execution with out-of-order support for priority operations
- **Approval/Disapproval Tracking**: Guardians vote on pending requests; thresholds determine outcomes
- **Threshold Configuration**: Per-action-type thresholds with automatic deadlock prevention (typically 3-of-5)
- **Submission/Approval Separation**: Request submitters cannot vote on their own requests, even if they are guardians
- **Vote Immutability**: Votes cannot be changed after casting
- **Auto-Cleanup**: Gas-bounded removal of expired requests (7-day default timeout)
- **Owner/Guardian Separation**: Contract owners cannot be guardians, preventing single points of failure
- **Action Permission Levels**: Configurable per-action submission permissions (Owner-only, Guardian-only, Owner OR Guardian)
- **Progressive Decentralization**: Guardian set can be swapped without contract changes (team → partners → council)

Integrated systems inherit from `Guardian` or `GuardianUpgradeable` and define domain-specific request types with custom execution logic. The system supports over 20 distinct action types across multiple contracts, each with configurable thresholds and submission permissions.

## Key Design Decisions

- **Threshold arithmetic enforces deadlock prevention**: `approvalThreshold + disapprovalThreshold > guardianCount` ensures every request eventually resolves
- **Self-voting prevention**: Structural constraint that separates action initiation from consensus approval
- **Three-tier submission permissions**: Owner-only actions (business decisions), Guardian-only actions (invariant-breaking operations like forced transfers), and Owner OR Guardian actions (emergency deactivations)
- **Sequential with priority escape hatch**: Requests normally execute in order, but recovery operations can jump the queue
- **Timeout without cleanup burden**: Expired requests do not block the queue; cleanup is optional and gas-limited
- **No string reverts**: All failures use custom errors for gas efficiency and clear debugging
- **Upgradeable integration**: Systems using Guardian can implement UUPS upgradeability while maintaining guardian protection on upgrade functions; authorization logic prevents unauthorized implementation changes
- **Guardian-only invariant-breaking actions**: Operations like forced client revocation or forced NFT transfers require Guardian-only submission to provide checks on owner power

## Finality & Failure Considerations

Guardian requests are on-chain operations subject to standard Ethereum finality. Once a request reaches threshold and executes, the state change is finalized per the underlying chain's consensus rules. The system does not perform cross-chain operations or external oracle calls during execution, so there is no delayed confirmation risk. Requests that fail execution due to invalid state remain in the queue and must be manually removed or allowed to expire. The timeout mechanism ensures abandoned requests do not permanently block the system, and the priority execution path allows critical recovery operations to proceed even if the queue is stalled.

## Access & Status

This system is patent-pending and code is private. The npm package was published for integration into related projects but is not publicly documented. I can provide:

- Architecture walkthrough covering threshold logic, state transitions, and deadlock prevention
- Discussion of integration patterns used in production systems
- Limited repository access subject to NDA and legal approval
