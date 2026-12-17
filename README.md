# Open Metals: Tokenized Physical Precious Metals System

## Overview

Open Metals is a permissioned blockchain protocol for tokenizing physical precious metals holdings across multiple professional vaults. The system implements a sophisticated multi-vault architecture where each vault operates its own branded NFT collection, manages encrypted inventory records, and coordinates conditional claims requiring off-chain title transfer approval.

**Key Architectural Features:**
- **Multi-Vault Factory Pattern**: Each vault gets dedicated NFT collection (e.g., "Brinks Gold Bars", "Loomis Gold Bars")
- **Two-Tier Inventory**: Untokenized (encrypted, private) → Tokenized (NFTs, public)
- **Conditional Claims**: NFTs represent claims requiring vault approval for title transfers
- **Privacy Layer**: Proxy Re-Encryption (PRE) for untokenized inventory
- **Trust/SPV Model**: Separation of legal title and beneficial ownership
- **Two-Layer Fees**: Protocol fees (Guardian-controlled) + Vault fees (vault-controlled)

This repository documents the architecture, design decisions, and operational model of a production system deployed on Ethereum Layer 2 networks (Base/Arbitrum), coordinating 12+ smart contracts through an inherited Guardian approval system.

## My Role

I served as the primary blockchain architect and implementer for this system, responsible for:

- **Multi-vault architecture**: Factory pattern for per-vault NFT collections with independent branding
- **Two-tier inventory system**: Encrypted untokenized records with Proxy Re-Encryption privacy layer
- **Conditional claim model**: Vault-approved title transfers for regulatory compliance
- **Guardian approval system**: Integrated across 12+ contracts with action-specific thresholds
- **Two-layer fee architecture**: Separate protocol (Guardian-controlled) and vault (vault-controlled) fee systems
- **Trust/SPV ownership model**: Dual ownership structure (title holder vs beneficial owner)
- **Deployment sequencing**: Coordinated deployment of core infrastructure, registries, vault systems, and token layers

## Why This Repository Exists

This documentation demonstrates end-to-end ownership of a regulated financial system—from problem definition through production deployment. It is written for senior engineers, security reviewers, and technically literate stakeholders who want to understand how multi-vault, privacy-preserving, conditionally-claimable tokenization works in practice.

**System Complexity:**
- **12+ interconnected contracts** with circular dependencies requiring careful deployment sequencing
- **Privacy layer** using cryptographic re-encryption for pre-tokenization inventory
- **Multi-party coordination** between vaults, guardians, compliance, and users
- **Conditional claims** where NFT ownership does not equal automatic physical custody rights
- **Dual fee systems** with separate governance (protocol vs vault control)

The emphasis is on correctness, authorization, privacy, finality-aware settlement, and failure containment in a system where on-chain state represents conditional claims to real-world physical assets.

## Why Code Is Private

The smart contracts and related infrastructure are subject to:

- Pending intellectual property filings
- Commercial confidentiality agreements
- Regulatory documentation requirements

This repository provides architectural depth without exposing implementation details, ABIs, or operational configurations.

## What You'll Find Here

The documentation is organized to progressively build understanding:

1. **Problem Space** – Why blockchain, why permissioned, why multi-vault, why privacy, why conditional claims
2. **Regulatory & Operational Constraints** – Multi-vault operations, custody separation, privacy requirements, title transfer rules
3. **Architecture** – Factory pattern, two-tier inventory, 12+ contract coordination, trust/SPV model, dual fee systems
4. **Contract Design** – Guardian authorization, vault NFT collections, PRE privacy layer, conditional claim flows, mint/burn/redeem
5. **Deployment Model** – Phased deployment of 12+ contracts, circular dependency resolution, upgrades, operational controls
6. **Lessons Learned** – Multi-vault complexity, privacy tradeoffs, conditional claim coordination, what worked, what didn't

## Assumptions

This documentation assumes familiarity with:

- Ethereum-compatible smart contracts (EVM)
- Proof-of-stake consensus and finality semantics
- Token standards (ERC-20, ERC-721 NFTs)
- Factory patterns for contract deployment
- Proxy Re-Encryption (PRE) concepts
- Trust/SPV ownership models
- Multi-signature governance patterns

## Structure

```
/docs/
  01-problem-space.md
  02-constraints.md
  03-architecture.md
  04-contract-design.md
  05-deployment-model.md
  06-lessons-learned.md
```

## Context

This repository is part of a broader portfolio demonstrating production blockchain systems. For additional projects and context, see the [main portfolio repository](https://github.com/IngloriousBasterd99/paulwest-portfolio).

## Tone and Purpose

This is not marketing material. It is technical documentation written by an engineer for other engineers. The goal is to convey design depth, operational awareness, and honest assessment of tradeoffs in a system where user funds and regulatory compliance are both at stake.

---

*This documentation reflects a system as deployed in 2025-2026. Regulatory frameworks, custody arrangements, and technical infrastructure continue to evolve.*
