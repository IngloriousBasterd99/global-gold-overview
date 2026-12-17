# Problem Space

## The Core Problem

Investors seeking exposure to precious metals face several structural inefficiencies:

1. **Custody overhead** – Physical gold requires secure storage, insurance, and regular audits
2. **Fractional ownership** – Minimum purchase sizes exclude smaller investors
3. **Settlement friction** – Transferring ownership through traditional custody chains takes days
4. **Verification costs** – Proving ownership and authenticity requires manual reconciliation
5. **Regulatory opacity** – Tracking provenance and compliance trails is document-intensive
6. **Multi-vault complexity** – Different custodians, jurisdictions, and storage facilities cannot interoperate
7. **Privacy limitations** – Pre-tokenization inventory visibility creates competitive and operational risks
8. **Title transfer barriers** – Legal ownership requires off-chain coordination that blockchain cannot enforce unilaterally

Global Gold addresses these by creating a digital representation of vaulted physical gold across multiple professional vaults, where each NFT represents a **conditional claim** to allocated metal that requires vault approval for title transfer. The system balances transparency (for tokenized assets) with privacy (for untokenized inventory) through cryptographic techniques.

## Why Blockchain

Blockchain provides three critical properties for this use case:

### 1. Cryptographic Ownership
Users hold tokens in self-custodied wallets or custodial accounts. Ownership is provable without relying on a single database or intermediary. This reduces counterparty risk and enables composability with DeFi infrastructure.

### 2. Transparent State
All minting, burning, and transfers are recorded on-chain. Auditors, regulators, and users can verify the token supply matches the custodied gold without accessing private databases. This transparency is enforceable at the protocol level, not just through operational policy.

### 3. Deterministic Settlement
Once a transaction is finalized on-chain, ownership transfer is irreversible and independently verifiable. This removes settlement ambiguity and enables programmable escrow, time-locks, and conditional transfers without trusted intermediaries.

## Why Not a Database

A traditional database could track ownership, but it introduces several failure modes:

- **Single point of trust** – Users must trust the database operator to not alter records
- **Opaque mutations** – State changes are not externally auditable without access controls
- **No composability** – Integrating with external systems requires bespoke APIs and trust relationships
- **Censorship risk** – The operator can freeze, reverse, or block transfers arbitrarily

Blockchain shifts trust from a single entity to the consensus protocol and on-chain logic, which is verifiable by all participants.

## Why Multi-Vault

A single-vault model creates operational and commercial constraints:

### Vault Independence
Different professional vaults (Brinks, Loomis, Malca-Amit, etc.) require independent branding, fee structures, and operational control. A single NFT collection cannot represent bars stored across multiple facilities with different custody agreements.

### Jurisdictional Diversity
Vaults operate in different jurisdictions with varying regulatory requirements. Separating per-vault collections isolates regulatory risk and enables compliance at the vault level.

### Competitive Dynamics
Vaults compete on storage fees, insurance, and service quality. A unified token obscures these differences and prevents market-driven pricing.

### Solution: Factory Pattern
The system deploys a separate ERC-721 NFT collection for each registered vault (e.g., "Brinks Gold Bars", "Loomis Gold Bars"). Each vault controls its own fee structure, inventory, and branding while sharing common protocol infrastructure (compliance, Guardian, emergency controls).

## Why Privacy for Untokenized Inventory

Vaults hold both tokenized and untokenized gold. Untokenized inventory represents:
- Newly acquired bars not yet allocated to clients
- Bars in transit between facilities
- Inventory reserved for future tokenization

### Operational Risk
Publishing full untokenized inventory on-chain exposes:
- **Competitive intelligence** – Other vaults can see acquisition patterns and pricing strategies
- **Security risks** – Public visibility of specific bar locations and quantities
- **Client confidentiality** – Some institutional clients require inventory privacy

### Solution: Proxy Re-Encryption (PRE)
Untokenized inventory records are encrypted on-chain using Proxy Re-Encryption. Only the vault and authorized auditors (with re-encryption keys) can decrypt these records. When a bar is tokenized, its details become public via the NFT metadata. This provides a two-tier system: **private until tokenized, transparent after**.

## Why Conditional Claims (Not Direct Ownership)

Blockchain can record beneficial ownership, but it **cannot enforce legal title transfer** of physical assets. This creates a fundamental problem:

### Legal vs Beneficial Ownership
- **Legal title** (physical custody rights): Controlled by the vault under custody agreements
- **Beneficial ownership** (economic claim): Represented by the NFT on-chain

An NFT transfer changes beneficial ownership instantly, but the vault must separately approve physical title transfer through off-chain legal and compliance processes.

### Why Not Automatic Transfer
Vaults cannot relinquish custody based solely on an on-chain transaction because:
1. **Regulatory compliance** – Title transfers require KYC/AML checks that blockchain cannot enforce
2. **Physical coordination** – Custody handover requires shipping, insurance, and facility access
3. **Legal protections** – Vaults are liable for custody breaches and cannot release assets without proper authorization

### Solution: Vault-Approved Claim Model
NFTs represent **conditional claims** that require vault approval for title transfer. The `TrustSPV` contract mediates this by:
1. Recording beneficial ownership changes (NFT transfers)
2. Requiring explicit vault approval for title transfers
3. Providing an on-chain audit trail of both ownership layers

This separates the instant, liquid, on-chain beneficial ownership from the regulated, custody-dependent title transfer process.

## Why Permissioned

Despite using a public blockchain (Base L2 / Arbitrum), the system operates under a permissioned model. This is not a design preference—it is a regulatory and operational requirement.

### Regulatory Requirements

Tokenizing physical assets subject to anti-money laundering (AML) and know-your-customer (KYC) regulations requires:

- **Verified identities** – Only whitelisted addresses can hold tokens
- **Transfer restrictions** – Transfers between arbitrary addresses are prohibited unless both parties are compliant
- **Reversibility controls** – In the event of legal orders or discovered fraud, the system must support token freezing or recovery

These requirements are incompatible with fully permissionless token models.

### Custody Requirements

The physical gold is held under institutional custody agreements. The custodian requires:

- **Control over minting** – Only authorized entities can issue new tokens
- **Burn coordination** – Token redemption must be synchronized with physical delivery or sale
- **Emergency controls** – In the event of custody breaches or insolvency, the system must be pausable

### Operational Requirements

Running a system where tokens represent legal claims on physical assets requires:

- **Controlled issuance** – Tokens cannot be minted without corresponding physical metal allocation
- **Sybil resistance** – Users cannot create unlimited addresses to bypass compliance checks
- **Failure containment** – Bugs in contracts or operational errors must be recoverable without forking the chain

## The Design Challenge

The challenge is to build a system that:

- Operates on a public blockchain (Base L2 / Arbitrum)
- Supports multiple independent vaults with separate branding and fee structures
- Protects untokenized inventory privacy while ensuring tokenized transparency
- Separates beneficial ownership (instant, on-chain) from legal title (vault-approved, off-chain)
- Enforces permissioned access controls at the contract level
- Remains auditable to external parties (within privacy constraints)
- Balances decentralization ideals with real-world legal and custody constraints

This tension—between **public blockchain infrastructure**, **multi-vault independence**, **privacy requirements**, **conditional claims**, and **regulatory compliance**—defines the architecture.

## What This System Is Not

Global Gold is not:

- **A fully decentralized protocol** – It has privileged guardian roles across all 12+ contracts
- **A bearer asset** – Transfers require compliance checks; NFT ownership ≠ automatic physical custody
- **A single-token system** – It's a multi-contract protocol with factory-deployed vault collections
- **A privacy-first system** – Tokenized assets are fully transparent; only untokenized inventory is encrypted
- **An automatic title transfer system** – NFTs represent conditional claims requiring vault approval
- **A stablecoin** – Tokens track gold value, not USD parity
- **A speculative asset** – Each NFT represents a specific allocated gold bar

Understanding these boundaries is critical to evaluating the design decisions that follow.
