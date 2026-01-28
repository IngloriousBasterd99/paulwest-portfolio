# Global Gold Protocol

## Overview

The Global Gold Protocol is an institutional-grade system for tokenizing vaulted precious metals on EVM-compatible chains (Arbitrum/Base). It provides atomic state transitions for collateralization, minting, redemption, and compliance enforcement through guardian-protected governance. The system implements a two-tier inventory architecture: all bars exist in encrypted on-chain records, but only user-requested bars are tokenized as NFTs. Privacy for untokenized inventory is achieved through Proxy Re-Encryption (PRE), allowing vaults to add inventory before customers onboard while maintaining selective disclosure. Each vault deploys its own branded NFT collection via factory pattern.

## Why Existing Solutions Were Insufficient

Existing precious metals tokenization platforms rely on centralized custodians with opaque proof-of-reserves and fragmented legal structures. They lack multi-party governance, privacy for pre-tokenization inventory, and flexible fee architectures that accommodate both protocol economics and individual vault operations. Standard ERC721 systems cannot represent untokenized inventory, forcing premature NFT creation and associated gas costs. Existing solutions also lack vault-to-vault migration capabilities, claim approval workflows for conditional NFT transfers, and the separation of legal title from beneficial ownership required for compliant collateralization.

## What Was Built

The protocol consists of multiple integrated contracts:

- **Two-Tier Inventory System**: `VaultInventoryRecord` stores all bars (tokenized and untokenized) with PRE-encrypted metadata; `GlobalGoldGoldBar` NFTs created only on user request
- **Per-Vault NFT Collections**: `VaultRegistry` deploys dedicated ERC721 collections per vault via factory pattern; each collection has unique branding (e.g., "Brinks Gold Bars")
- **Privacy via Proxy Re-Encryption**: Untokenized inventory encrypted with vault's PRE public key; re-encryption keys allow client-side decryption without vault assistance
- **Trust/SPV Collateralization**: Dual-ownership model separating legal title (`titleHolder`) from beneficial ownership; collateralized bars transfer title to TrustSPV contract while user retains beneficial rights
- **Two-Layer Fee Architecture**: `ProtocolFeeRegistry` (Guardian-controlled, goes to protocol treasury) separate from vault-specific fees (vault-controlled, goes to vault treasury)
- **Guardian Multi-Sig Governance**: 3-of-5 threshold for critical operations (vault registration, contract upgrades, forced actions); operational functions (inventory, tokenization) require no guardian approval
- **Asset Type Registry**: Global registry of accepted gold standards (LBMA 400oz, Comex 100oz, Kilobar) with purity rules and accepted refiners
- **Claim/Transfer Approval Flow**: NFTs are conditional claims; vault approval required for title-changing operations due to off-chain legal documentation requirements
- **USG Lock Mechanism**: Tokens locked in user wallets (not escrowed) during pending claims; prevents double-spend while maintaining user custody
- **Lazy Registration**: Vaults can add inventory before customers onboard; wallet linking happens separately, with immediate access to historical inventory
- **Vault-to-Vault Migration**: Atomic movement of bars between vaults preserving collateralization status; handles physical custody transfer coordination

The Guardian system was extracted as a standalone npm package and is covered separately in this portfolio.

## Key Design Decisions

- **Two-tier inventory architecture**: Separates all inventory (encrypted records) from tokenized inventory (NFTs); reduces gas costs and allows gradual user onboarding
- **PRE for privacy**: Proxy Re-Encryption provides Canton-equivalent privacy on public EVM chains; re-encryption keys enable client-side decryption without vault intermediation
- **Factory pattern for vault collections**: Each vault deploys its own NFT contract with unique branding; enables vault differentiation while sharing core infrastructure
- **Lazy registration**: Vaults create `clientId` without wallet address; customers can onboard months later with immediate access to historical inventory
- **Two-layer fee separation**: Protocol fees (Guardian-controlled, negotiable overrides) distinct from vault fees (vault-controlled, competitive differentiation); prevents fee conflicts
- **Vault-controlled operations**: High-frequency actions (inventory upload, client registration, tokenization, claim approvals) do not require guardian approval; maintains operational velocity
- **Guardian-only invariant-breaking actions**: Operations like forced client revocation require Guardian-only submission; provides check on owner power
- **Conditional claim NFTs**: NFTs represent claims requiring vault approval for transfer; accommodates off-chain legal title transfer and KYC verification
- **USG lock vs escrow**: Tokens locked in user wallets rather than escrowed; simpler accounting, lower gas, better UX
- **All contracts UUPS upgradeable**: Universal upgradeability with Guardian-controlled authorization; enables bug fixes and feature additions without data migration
- **Batch operations**: Support for bulk inventory uploads (100 bars) and client registration (50 clients) with 40-50% gas savings

## Finality & Failure Considerations

The system targets L2 deployments (Arbitrum, Base) where proof-of-stake finality occurs within seconds to minutes. All tokenization, collateralization, and claim operations are atomic: either the entire state transition succeeds or nothing changes. The claim approval workflow introduces asynchronous coordination: users request claims (USG locked), vaults approve off-chain after KYC verification, then anyone can execute the transfer. If vault approval times out (7-day default), locked USG automatically releases. For cross-vault migrations, physical bar movement must be confirmed before on-chain finalization; guardian approval required to prevent custody discrepancies. Reorg risk is managed through event listener confirmation depths; manual reconciliation required if reorgs occur post-database-update. The system does not implement automatic failure recovery from vault custody failures; discrepancies between on-chain state and physical inventory require guardian intervention and manual attestation correction.

## Access & Status

This system is private due to institutional partnerships and regulatory positioning. Code cannot be shared without legal authorization. The system is documented in comprehensive requirements (v1.5, 1280 lines) and implementation plans covering 14 contracts with detailed Guardian action matrices. I can provide:

- Architectural discussion of two-tier inventory, PRE privacy model, and claim approval workflow
- Two-layer fee architecture rationale and vault economics design
- Guardian integration patterns across multiple contracts with action permission matrices
- Factory pattern implementation and UUPS upgradeability strategy
- Requirements document review covering all 20 functional requirements
- Limited access to Guardian system npm package subject to NDA
