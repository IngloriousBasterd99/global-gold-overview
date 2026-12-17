# Constraints

## Regulatory Constraints

### KYC/AML Compliance

All token holders must undergo identity verification before receiving tokens. This introduces several technical requirements:

1. **Address Whitelisting** – Only approved addresses can hold tokens. Transfers to non-whitelisted addresses must revert.
2. **Jurisdictional Restrictions** – Certain jurisdictions prohibit holding tokenized securities. The system must support regional blocklists.
3. **Ongoing Monitoring** – User status can change (e.g., sanctions list additions). The system must support dynamic revocation of permissions.

These constraints require an on-chain authorization registry that is updated by off-chain compliance processes.

### Securities Regulation

Depending on jurisdiction, tokenized gold may be classified as a security, commodity, or regulated financial instrument. This affects:

- **Issuance controls** – Tokens cannot be freely minted by users (unlike permissionless tokens)
- **Transfer restrictions** – Secondary transfers may require additional compliance checks
- **Disclosure requirements** – The system must support audit trails for regulatory reporting

### Legal Ownership

Each token represents a fractional claim on allocated physical gold. This means:

- Token supply must always match the grams of gold held in custody (or exceed it with margin, never fall below)
- Redemptions (burning tokens for physical metal) must be coordinated with the custodian
- In the event of custody insolvency, token holders have pro-rata claims on remaining assets

The smart contracts cannot enforce physical custody—they can only enforce issuance and burn discipline.

## Custody Constraints

### Multi-Vault Operations

The system supports multiple independent vaults (Brinks, Loomis, Malca-Amit, etc.), each with its own:

- **Custody agreements** – Different insurance, fee structures, and jurisdictional requirements
- **Operational processes** – Varying business hours, audit schedules, and settlement procedures
- **Branding and client relationships** – Each vault maintains independent commercial identity

This creates coordination challenges:

- **Per-vault inventories** – The system must track untokenized and tokenized gold separately for each vault
- **Independent fee structures** – Protocol fees (Guardian-controlled) vs vault fees (vault-controlled) require separate accounting
- **Cross-vault transfers** – Moving an NFT between vault collections requires physical bar movement (not supported in v1.5)
- **Vault registration** – Adding new vaults requires Guardian approval and factory deployment of new NFT collections

### Allocation Model

The physical gold is held in **allocated accounts**, meaning specific bars (with serial numbers, weights, refiners) are assigned to each vault's inventory. This differs from unallocated accounts where users have claims on a general pool.

Allocated custody provides:

- **Audit clarity** – The exact serial numbers and weights of bars are known
- **Insolvency protection** – Allocated metal is segregated from the custodian's balance sheet
- **NFT specificity** – Each ERC-721 token represents a specific bar, not fungible claims

But it introduces operational complexity:

- **Two-tier inventory system** – Vaults hold both untokenized (private, encrypted) and tokenized (public, NFT) bars
- **Privacy requirements** – Untokenized inventory must be encrypted to protect competitive intelligence
- **Tokenization coordination** – Moving a bar from untokenized → tokenized requires vault approval and metadata publication
- **Redemption coordination** – Burning an NFT and releasing physical custody requires vault approval of title transfer

### Conditional Title Transfer

Blockchain can record **beneficial ownership** (who has economic claim to an asset), but it **cannot enforce legal title transfer** (who has physical custody rights). This creates a fundamental constraint:

- **NFT transfer is instant** – Beneficial ownership changes on-chain in seconds
- **Title transfer requires vault approval** – Physical custody handover requires KYC/AML, insurance, shipping coordination
- **NFTs represent conditional claims** – Owning an NFT does not automatically grant physical custody rights

The system must separate these two ownership layers and provide mechanisms for vault-approved title transfer through the `TrustSPV` contract.

### Custodian Latency

Vaults operate on business-day schedules, not 24/7 blockchain time. This creates mismatches:

- Tokenization requests cannot be fulfilled until the vault confirms bar allocation (next business day)
- Redemptions (NFT burn + title transfer) require off-chain settlement processes (wire transfers, physical delivery logistics)
- Audits are periodic, not real-time
- Privacy re-encryption key management requires vault coordination

The system must decouple user-facing blockchain operations from vault-facing settlement operations.

### Insurance and Risk

The custodian provides insurance for theft, loss, and certain operational failures. But this insurance does not cover:

- Smart contract bugs or exploits
- Loss of private keys by users
- Oracle failures or incorrect pricing data

The system must make clear where custody risk ends and protocol risk begins.

## Privacy Constraints

### Untokenized Inventory Confidentiality

Vaults hold both tokenized (NFTs, public) and untokenized (pre-allocation, private) gold bars. Publishing untokenized inventory on-chain creates operational and competitive risks:

1. **Competitive Intelligence** – Other vaults can observe acquisition patterns, pricing, and inventory strategies
2. **Security Risks** – Public visibility of specific bar locations and quantities increases theft risk
3. **Client Confidentiality** – Some institutional clients require inventory privacy before public tokenization

### Privacy Solution: Proxy Re-Encryption (PRE)

The system uses Proxy Re-Encryption to store encrypted inventory records on-chain:

- **Vault encrypts** – Untokenized bar records are encrypted with the vault's public key
- **On-chain storage** – Encrypted records are stored in `VaultInventoryRecord` contract
- **Re-encryption keys** – Vault can grant temporary decryption access to auditors without exposing master keys
- **Tokenization reveals** – When a bar is tokenized (minted as NFT), its metadata becomes fully public

This creates a **two-tier transparency model**: private until tokenized, fully transparent after.

### Privacy Constraints

PRE introduces operational complexity:

- **Key management** – Vaults must securely manage encryption keys and re-encryption proxies
- **Auditability** – Auditors need re-encryption keys to verify inventory without full decryption
- **Gas costs** – Storing encrypted records on-chain is more expensive than plaintext
- **Revocation** – If a re-encryption key is compromised, the vault must rotate keys and re-encrypt records

### Privacy Boundaries

Important limitations:

- **Tokenized assets are fully public** – NFT metadata, ownership, and transfer history are transparent
- **Encrypted ≠ anonymous** – Metadata leakage (record count, timing, transaction patterns) can reveal information
- **Trust in vault** – The vault can decrypt its own untokenized inventory; PRE only protects against external observers

## Operational Constraints

### Guardian Authorization Model

To enforce permissioned access and respond to regulatory events, the system uses a **Guardian approval system**—a multi-signature authorization pattern inherited directly into the token contract. 

Key characteristics:

- **Multiple guardian addresses** (typically 3-5) are authorized to approve actions
- **Approval threshold** – Actions require M-of-N guardian approvals before execution
- **Built-in contract logic** – The Guardian system is inherited, not an external multisig
- **Action-specific thresholds** – Different actions (mint, burn, pause) can require different approval counts

This introduces centralization risk through the guardian addresses, but distributes control across multiple stakeholders rather than a single key.

### Upgrade Strategy

The system must support upgrades for:

- Bug fixes
- Regulatory compliance changes
- Feature additions (e.g., new token types for different metal grades)

Upgradeable contracts introduce complexity and risk. The system uses a proxy pattern with time-locked upgrades, but this still requires trust in the upgrade governance process.

### 24/7 Availability vs Business Hours

Users expect blockchain systems to operate 24/7. But the custodian, compliance team, and legal support operate on business schedules. This creates operational challenges:

- Emergency pauses may not be reversible until business hours
- Compliance approvals (whitelist additions) are batched daily
- Audits and reconciliations happen periodically, not continuously

The system must be designed to tolerate delays between user actions and off-chain confirmations.

## Blockchain Infrastructure Constraints

### Base L2 / Arbitrum Finality

The system targets Ethereum Layer 2 networks (Base, Arbitrum) with different finality semantics:

#### Base (Optimistic Rollup)
1. **Block Time** – ~2 seconds per block
2. **Soft Finality** – Immediate (assuming no fraud)
3. **Challenge Period** – 7-day withdrawal delay to L1 for fraud proofs
4. **L1 Checkpoint Finality** – State roots posted to Ethereum mainnet

#### Arbitrum (Optimistic Rollup)
1. **Block Time** – ~0.25 seconds per block
2. **Soft Finality** – Immediate (assuming no fraud)
3. **Challenge Period** – 7-day withdrawal delay to L1 for fraud proofs
4. **L1 Checkpoint Finality** – State roots posted to Ethereum mainnet

For a financial system dealing with physical asset claims, this affects:

- **Settlement confidence** – High-value operations (vault registration, Guardian actions) should wait for L1 checkpoint finality
- **Audit reconciliation** – Off-chain systems should trust L1-checkpointed state for legal compliance
- **Reorg risk** – L2 blocks can theoretically reorg before L1 checkpointing (though rare)
- **Emergency response** – Pauses and Guardian interventions must account for pre-checkpoint uncertainty

### Gas Cost Economics

L2 networks have significantly lower gas costs than Ethereum mainnet, enabling more complex on-chain logic. But this must be balanced with:

- **State bloat** – Storing encrypted inventory records, whitelist registries, and per-vault data is feasible but not free
- **Multi-contract coordination** – 12+ interconnected contracts with cross-contract calls increase gas consumption
- **Batch operations** – Guardian approvals, vault inventory updates, and compliance checks should be gas-efficient
- **Denial-of-service** – Complex authorization checks (Guardian M-of-N, PRE encryption/decryption gas estimates) must not make transactions prohibitively expensive

### External Dependencies

The system relies on:

- **L2 sequencer** (Base/Arbitrum) – Transaction ordering and soft finality
- **Ethereum mainnet** – L1 checkpoint finality for security guarantees
- **RPC providers** – Off-chain systems querying state
- **PRE encryption infrastructure** – Key management and re-encryption services (off-chain)

Each of these is a potential failure domain.

## Risk Boundaries

The system cannot eliminate risk, only manage it. Key boundaries:

1. **Smart Contract Risk** – Bugs, exploits, or logic errors in the contracts
2. **Custody Risk** – Custodian insolvency, theft, or fraud
3. **Oracle Risk** – If pricing or supply data is fed from off-chain sources
4. **Regulatory Risk** – Changes in legal frameworks that prohibit continued operation
5. **Guardian Key Risk** – Compromise or loss of privileged role keys

Each of these is documented, monitored, and has defined escalation procedures. But none can be fully eliminated in a permissioned tokenization system.

## Design Implications

These constraints drive several architectural decisions:

- **Multi-vault factory pattern** – Each vault gets its own NFT collection with independent branding and fee structure
- **Two-tier inventory system** – Untokenized (encrypted, private) and tokenized (NFT, public) tracking
- **Proxy Re-Encryption** – Privacy layer for untokenized inventory with auditor re-encryption keys
- **Conditional claim model** – NFTs represent beneficial ownership; title transfer requires vault approval via `TrustSPV`
- **Dual fee architecture** – Protocol fees (Guardian-controlled) and vault fees (vault-controlled)
- **Whitelist registries** – Per-vault client authorization (`VaultClientRegistry`) + global compliance (`GlobalGoldCompliance`)
- **Guardian approval system** – Inherited multi-signature logic across 12+ contracts
- **Emergency pause** – Global circuit breaker (`GlobalGoldEmergencyPause`) for catastrophic failures
- **Checkpoint-aware settlement** – Critical operations wait for L1 Ethereum finality
- **Phased deployment** – 12+ contracts with circular dependencies require careful sequencing

The architecture chapter explains how these constraints are addressed.
