# Architecture

## System Components

The Global Gold system spans on-chain contracts, off-chain coordination services, and external dependencies. Understanding the boundaries between these components is critical.

### On-Chain Components

The Global Gold system is composed of 12+ smart contracts, nearly all of which inherit Guardian approval functionality. The architecture uses a **factory pattern** to deploy separate NFT collections per vault.

**Core Infrastructure:**
1. **GlobalGoldCompliance** – Protocol-wide KYC/AML verification (inherits Guardian)
2. **GlobalGoldEmergencyPause** – Protocol-wide circuit breaker (inherits Guardian)

**Registry System:**
3. **AssetTypeRegistry** – Defines gold types, purity grades (inherits Guardian)
4. **VaultRegistry** – Multi-vault registration and coordination (inherits Guardian)
5. **VaultClientRegistry** – Per-vault client relationships, delinquency tracking (inherits Guardian)
6. **VaultInventoryRecord** – Per-vault two-tier inventory (Untokenized/Tokenized/Redeemed) with PRE encryption (inherits Guardian)
7. **ProtocolFeeRegistry** – Protocol-level fee structures (Guardian-controlled) (inherits Guardian)

**Token Layer (Factory Pattern):**
8. **GlobalGoldGoldBar (Factory)** – Factory deploys per-vault ERC-721 collections (e.g., "Brinks Gold Bars", "Loomis Gold Bars") (inherits Guardian)
   - Each vault gets dedicated NFT contract with custom name, symbol, branding
   - Each vault collection operates independently with vault-specific fee structure
9. **GlobalGoldUSG** – ERC-20 fractional gold-backed token (inherits Guardian)
10. **AllocationManager** – Vesting and allocation logic (inherits Guardian)
11. **TransferLogger** – Audit trail for all transfers

**Trust/SPV Layer:**
12. **TrustSPV** – Vault-approved title transfer coordination (inherits Guardian)
    - Separates beneficial ownership (NFT) from legal title (vault custody)
    - Requires vault approval for physical custody handover

**Guardian Coordination:**
- Same set of guardian addresses controls all contracts (3-of-5 for most actions)
- Each contract can have action-specific approval thresholds (e.g., emergency pause = 2-of-5, vault registration = 4-of-5)
- Creates coordinated, multi-signature governance across entire protocol
- All critical operations (vault registration, NFT collection deployment, protocol fee changes, emergency pause) require guardian approval

**Privacy Layer:**
- **Proxy Re-Encryption (PRE)** – Untokenized inventory encrypted on-chain in `VaultInventoryRecord`
- **Re-encryption keys** – Vaults grant temporary auditor access without exposing master keys
- **Two-tier visibility** – Untokenized (encrypted) → Tokenized (public NFT metadata)

### Off-Chain Components

1. **Compliance Service** – KYC/AML verification, updates `GlobalGoldCompliance` and `VaultClientRegistry`
2. **Vault Interfaces** (multiple) – Each vault operates independent systems:
   - Confirms metal allocations for tokenization
   - Manages PRE encryption keys for untokenized inventory
   - Approves title transfers via `TrustSPV`
   - Processes redemptions (physical delivery or conversion)
3. **PRE Key Management Service** – Handles encryption, decryption, and re-encryption key distribution for auditors
4. **Guardian Coordination Service** – Coordinates multi-signature approvals across guardian addresses
5. **Monitoring and Alerting** – Tracks contract state, L1 checkpoint finality, anomaly detection, encrypted inventory integrity
6. **User Interface** – Web application for:
   - Viewing per-vault NFT collections
   - Requesting tokenization (vault-specific)
   - Initiating redemption with title transfer approval
   - Monitoring beneficial ownership vs title status

### External Dependencies

1. **Base L2 / Arbitrum** – Block production, transaction execution, sequencer operation
2. **Ethereum Mainnet** – L1 checkpoint finality for settlement confidence
3. **Physical Vaults** (multiple) – Independent vaulting, insurance, metal handling across Brinks, Loomis, Malca-Amit, etc.
4. **Legal Framework** – Jurisdictional compliance, custody agreements, title transfer rules
5. **PRE Infrastructure** – Cryptographic libraries for Proxy Re-Encryption

## Trust Boundaries

### What the Blockchain Guarantees

The on-chain contracts enforce:

- **Authorization** – Only whitelisted addresses (`GlobalGoldCompliance` + `VaultClientRegistry`) can receive tokens
- **Beneficial ownership** – NFT ownership is cryptographically provable and instantly transferable
- **Guardian coordination** – Critical operations require M-of-N approval across all 12+ contracts
- **Transfer atomicity** – Once an L2 transaction is finalized (and L1-checkpointed), it cannot be reversed by the protocol
- **Partial transparency** – Tokenized assets (NFTs) are fully public; untokenized inventory is encrypted
- **Audit trails** – All state changes (except encrypted inventory details) are publicly auditable

### What the Blockchain Cannot Guarantee

The contracts **cannot** enforce:

- **Physical custody** – Whether gold actually exists in vaults (requires off-chain audits)
- **Legal title transfer** – Blockchain records beneficial ownership, not physical custody rights
- **Vault solvency** – Whether vaults can fulfill redemptions
- **PRE key security** – Whether vault encryption keys are managed securely off-chain
- **Regulatory compliance** – Whether users are truthful in KYC processes
- **Guardian honesty** – Whether guardians act in accordance with off-chain agreements
- **Cross-vault coordination** – Physical bar transfers between vaults (not supported in v1.5)

### Conditional Claims Model

**Critical Distinction**: NFT ownership ≠ automatic physical custody rights.

- **Beneficial ownership** (on-chain): Represented by NFT, instantly transferable, cryptographically provable
- **Legal title** (off-chain): Controlled by vault, requires approval for physical custody handover via `TrustSPV`

**Why This Matters:**
- User A can transfer an NFT to User B on-chain in seconds (beneficial ownership changes)
- But the vault must separately approve title transfer through compliance, insurance, and shipping coordination
- The NFT represents a **conditional claim** that the vault has committed to honor (subject to regulatory and operational requirements)

**Trust Layer:**
- Users trust the vault to honor title transfer requests for NFTs they own
- Vaults trust the Guardian to not approve fraudulent tokenization
- Both parties trust the blockchain to accurately record beneficial ownership

These trust assumptions are documented in custody agreements, monitored through audits, and mitigated through insurance and legal recourse.

## Architectural Layers

### Layer 1: Consensus and Finality

Base L2 (or Arbitrum) provides the execution environment. Key properties:

- **Fast block time** (~2 seconds on Base) for responsive user experience
- **L1 checkpoint finality** – State is periodically checkpointed to Ethereum mainnet
- **Ethereum security inheritance** – Checkpointed state is secured by Ethereum consensus
- **Low gas costs** – Enables complex multi-contract interactions economically

For high-value operations (large NFT mints, vault registrations), the system waits for L1 checkpoint finality before coordinating with off-chain custodians.

### Layer 2: Contract Logic

The smart contracts enforce:

- **Permissioned transfers** – Both sender and recipient must be whitelisted
- **Mint/burn discipline** – Only the Guardian can issue or destroy tokens
- **Invariant checks** – Total supply must not exceed custodied metal (enforced through Guardian coordination)

The contracts do not contain oracles or pricing logic. They are strictly for ownership tracking and authorization.

### Layer 3: Off-Chain Coordination

The compliance service and custodian interface operate off-chain:

- **Whitelist updates** – Submitted as transactions by the Guardian after KYC approval
- **Mint confirmations** – Submitted after custodian confirms metal allocation
- **Redemption processing** – Burn transactions trigger off-chain physical delivery or conversion

This layer bridges blockchain time (24/7, 2-second blocks) with business time (weekdays, batch processes).

### Layer 4: User Interface

The web application provides:

- **Wallet integration** – MetaMask, WalletConnect, etc.
- **Balance queries** – Read-only contract calls
- **Mint/redeem requests** – User-initiated actions that trigger off-chain workflows
- **Compliance status** – Display whether the user's address is whitelisted

The UI is stateless and does not hold private keys. It is purely a query and transaction construction layer.

## Failure Domains

### Contract Exploit

If the token contract is compromised:

- **Emergency pause** – Guardian can halt all transfers
- **Upgrade path** – New implementation can be deployed via proxy
- **No automatic rollback** – Blockchain state cannot be reversed without a hard fork

Mitigation: Formal verification, extensive testing, audits, bug bounties.

### Guardian Address Compromise

If M guardian addresses are compromised:

- **Unauthorized minting** – Attackers could approve issuance of unbacked tokens
- **Whitelist manipulation** – Attackers could approve non-compliant addresses
- **Emergency actions** – Attackers could approve pauses or upgrades
- **Contract-level defense** – Requires M compromised addresses, not just one

Mitigation: 
- Hardware wallets for all guardian addresses
- Geographic and organizational distribution (compromising M addresses requires coordinated attack across jurisdictions)
- Monitoring for anomalous approval patterns (alerts on unexpected action requests)
- Regular key rotation procedures
- Legal accountability (all guardian address controllers are known entities)

### Custodian Insolvency

If the custodian cannot fulfill redemptions:

- **Tokens remain on-chain** – Users can still transfer among whitelisted addresses
- **No physical backing** – Tokens become claims on a bankrupt estate
- **Legal recourse** – Token holders have pro-rata claims under custody agreements

Mitigation: Custodian selection (regulated, insured, audited), regular reconciliation, diversification if scale permits.

### L2 Network Failure

If the L2 network (Base/Arbitrum) halts or reorgs catastrophically:

- **Pre-checkpoint uncertainty** – State is not final until Ethereum L1 checkpoint
- **Extended downtime** – Users cannot transact until network recovers
- **No native L1 deployment** – The system does not have a deployment on Ethereum mainnet

Mitigation: Base and Arbitrum have mature security models, but the system is fundamentally dependent on L2 availability. The multi-contract architecture could be deployed to multiple L2s for redundancy.

### Compliance Service Outage

If the compliance service is unavailable:

- **No new whitelist updates** – Existing users can transact, new users cannot onboard
- **No immediate risk** – The blockchain continues operating normally
- **Operational delay** – Backlogs accumulate until service recovers

Mitigation: High availability infrastructure, backup processes for manual whitelist submission.

## Data Flow: Tokenization (Untokenized → NFT)

To understand how the system works, consider the tokenization flow for a single gold bar:

### Phase 1: Untokenized Inventory (Private)

1. **Vault acquires bar** (off-chain) – Purchases from refiner, receives in facility
2. **Vault encrypts record** (off-chain) – Uses PRE to encrypt bar details (serial, weight, refiner, purity)
3. **Vault submits encrypted record** (on-chain) – Writes to `VaultInventoryRecord` as Tier 0 (Untokenized)
   - Record is on-chain but unreadable without decryption key
   - Auditors can request re-encryption keys for verification
4. **Inventory tracked privately** – Bar is in vault but not publicly visible

### Phase 2: Client Allocation Request

5. **User requests allocation** (off-chain) – Submits KYC, transfers fiat or physical gold to vault
6. **Compliance approves** (off-chain) – Verifies identity, adds address to `GlobalGoldCompliance` and `VaultClientRegistry`
7. **Vault selects bar** (off-chain) – Chooses specific bar from untokenized inventory for this client

### Phase 3: Tokenization (Guardian-Approved)

8. **Guardian addresses propose tokenization** (on-chain) – Reference encrypted record, target user address, vault collection
9. **Guardian approval threshold met** (on-chain) – 3-of-5 guardians approve
10. **NFT mints automatically** (on-chain) – When threshold met, NFT is minted in vault-specific collection (e.g., "Brinks Gold Bars #42")
11. **Inventory tier updates** (on-chain) – `VaultInventoryRecord` moves bar from Tier 0 (Untokenized) → Tier 1 (Tokenized)
12. **Bar details become public** (on-chain) – NFT metadata includes serial number, weight, refiner, purity (no longer encrypted)

### Phase 4: User Ownership

13. **User receives NFT** (on-chain) – Can now transfer beneficial ownership freely (subject to compliance)
14. **Title remains with vault** (off-chain) – Physical custody still controlled by vault until title transfer approval

**Key Point**: Tokenization makes bar details **public**. The privacy layer only protects **untokenized** inventory.

## Data Flow: Redemption (NFT → Physical Custody)

The redemption flow coordinates beneficial ownership (NFT) and legal title (physical custody):

### Phase 1: Redemption Request

1. **User initiates redemption** (via UI, off-chain) – Specifies NFT tokenId to redeem, requests physical delivery or conversion
2. **Compliance verified** (on-chain) – `GlobalGoldCompliance` checks user still approved
3. **Client status checked** (on-chain) – `VaultClientRegistry` checks not delinquent, no outstanding vault fees

### Phase 2: Title Transfer Approval (TrustSPV)

4. **User submits title transfer request** (on-chain) – Records intent in `TrustSPV` contract
5. **Vault reviews request** (off-chain) – Verifies insurance, shipping logistics, KYC/AML for physical delivery
6. **Vault approves title transfer** (on-chain) – Vault address submits approval to `TrustSPV`
   - This is the critical step: vault relinquishes custody claim
7. **Title transfer recorded** (on-chain) – `TrustSPV` records that User has both beneficial ownership (NFT) and title approval

### Phase 3: NFT Burn (Guardian-Approved)

8. **Guardian addresses propose burn** (on-chain) – Reference NFT tokenId and approved title transfer
9. **Guardian approval threshold met** (on-chain) – 3-of-5 guardians approve
10. **NFT burns automatically** (on-chain) – When threshold met, NFT is destroyed
11. **Inventory tier updates** (on-chain) – `VaultInventoryRecord` moves bar from Tier 1 (Tokenized) → Tier 2 (Redeemed)
12. **Title transfer finalized** (on-chain) – `TrustSPV` marks title as transferred

### Phase 4: Physical Delivery

13. **Vault notified** (off-chain) – Monitors burn event, confirms physical delivery or conversion
14. **User receives gold** (off-chain) – Physical shipment, vault pickup, or conversion to unallocated account
15. **Audit trail** (on-chain) – All events (request → approval → burn → delivery) are permanently recorded

**Critical Sequence**: 
- Title transfer approval (Step 6) **must** happen before burn (Step 10)
- If vault refuses title transfer, NFT remains (user keeps beneficial ownership but no physical custody)
- If burn happens before delivery, user has legal recourse under custody agreements (NFT is already destroyed)

**Why This Complexity**: 
- Prevents user from claiming physical gold while retaining NFT (double-spend)
- Prevents vault from burning NFT without approving title transfer (theft)
- Creates on-chain audit trail of both ownership layers

## Monitoring and Auditability

### On-Chain Monitoring

The system emits events for:

- **NFT lifecycle**: Mints (tokenization), burns (redemption), transfers (beneficial ownership changes)
- **Inventory transitions**: Tier 0 → Tier 1 (tokenization), Tier 1 → Tier 2 (redemption)
- **Title transfers**: `TrustSPV` approval events (vault-approved custody handovers)
- **Compliance updates**: Whitelist additions/removals (`GlobalGoldCompliance`, `VaultClientRegistry`)
- **Guardian actions**: Approvals, disapprovals, action executions across all 12+ contracts
- **Vault operations**: New vault registrations, fee structure changes, emergency pauses
- **Encrypted inventory**: New untokenized records added (metadata visible, contents encrypted)

These events are indexed and monitored for:

- **Anomaly detection** – Unusually large tokenizations, unexpected vault registrations, suspicious approval patterns
- **Reconciliation** – Matching on-chain NFT supply + untokenized inventory (via re-encryption keys) to physical vault audits
- **Audit trails** – Generating regulatory reports showing full chain of custody from untokenized → tokenized → redeemed
- **Privacy integrity** – Detecting unauthorized decryption attempts or anomalous encrypted record patterns

### Checkpoint Awareness

Critical operations (vault registration, large tokenizations, title transfers, Guardian threshold changes) wait for L1 checkpoint finality. The monitoring system tracks:

- Latest L1 checkpoint on Ethereum mainnet
- Time since last checkpoint (alerts if >60 minutes on Base/Arbitrum)
- L2 sequencer uptime and reorg detection (rare but monitored)
- Guardian approval coordination latency (alerts if M-of-N threshold not met within expected timeframes)

### Off-Chain Reconciliation

**Per-Vault Daily Reconciliation**:
- Decrypt untokenized inventory (Tier 0) using vault PRE keys
- Count tokenized NFTs (Tier 1) from on-chain supply
- Sum redeemed bars (Tier 2) from historical burns
- Compare to physical vault audit reports (bar counts, weights, serial numbers)

**Protocol-Wide Weekly Reconciliation**:
- Aggregate all vault inventories (requires re-encryption keys from each vault)
- Compare total tokenized + untokenized + redeemed to physical audit reports across all vaults
- Verify protocol fee collection matches expected rates
- Verify vault fee collection is independent and not double-counted

**Alert Thresholds**:
- Per-vault discrepancy >0.5% triggers investigation
- Protocol-wide discrepancy >0.1% triggers Guardian review
- Missing PRE decryption keys for >48 hours triggers escalation

### Privacy Audit Considerations

**Public Auditability** (no special access required):
- NFT supply, ownership, transfer history (Tier 1)
- Guardian approval patterns across all contracts
- Protocol fee collection and distribution
- Vault registration timeline and fee structures

**Private Auditability** (requires re-encryption keys):
- Untokenized inventory counts and details (Tier 0)
- Pre-tokenization bar serial numbers and weights
- Cross-vault inventory distribution (for auditors with keys from multiple vaults)

**Trade-off**: Transparency for tokenized assets vs. privacy for untokenized inventory creates two-tier audit requirements. Regulators and auditors need vault cooperation (re-encryption keys) for full visibility.

## Upgrade Strategy

All contracts use the **UUPS (Universal Upgradeable Proxy Standard)** pattern:

- **Proxy contract** – Holds state, delegates calls to implementation
- **Implementation contract** – Contains logic, can be replaced via Guardian approval
- **Upgrade logic in implementation** – Prevents accidental bricking (upgrade function must exist in new implementation)

### Upgrade Process

Upgrades for any of the 12+ contracts follow a Guardian-approved process:

1. **Guardian proposes new implementation** (on-chain) – References proxy, new implementation address, initialization data
2. **Guardian approval threshold** (on-chain) – 4-of-5 guardians must approve upgrades (higher threshold than minting/burning)
3. **Time-lock delay** (on-chain) – 48-hour delay before execution (for non-emergency upgrades)
4. **Stakeholder review period** – During delay, community can review new implementation
5. **Execution or abort** (on-chain) – After delay, upgrade executes automatically or Guardian can abort if issues discovered

### Emergency Upgrades

For critical security fixes:
- **Reduced time-lock** – 24-hour delay (still requires 4-of-5 Guardian approval)
- **Immediate pause** – `GlobalGoldEmergencyPause` can halt all contracts (2-of-5 guardians) while upgrade is prepared
- **No time-lock bypass** – Even emergencies require at least 24-hour delay to prevent instant backdoors

### Multi-Contract Coordination

Upgrading 12+ interconnected contracts requires careful sequencing:
- **Dependency order** – Upgrade registries before token contracts (to avoid state inconsistencies)
- **Backward compatibility** – New implementations must be compatible with existing registries
- **Staged rollout** – Test upgrades on per-vault basis before protocol-wide deployment
- **Rollback plan** – Guardian can revert to previous implementation if critical bugs discovered

This balances agility (bug fixes, feature additions) with caution (no instant backdoors, community oversight).

## Security Model Summary

The system's security depends on:

1. **L2 consensus** – Honest sequencer and validator operation (Base/Arbitrum)
2. **Ethereum L1 finality** – L1 checkpointed state is irreversible (settlement confidence)
3. **Guardian integrity** – M-of-N guardian addresses operate honestly across all 12+ contracts (no collusion, no M-address compromise)
4. **Multi-vault reliability** – Physical gold is secured, insured, and audited across multiple independent vaults
5. **Contract correctness** – All 12+ contracts are bug-free and unexploitable
6. **Cross-contract integrity** – Registry data used by token contracts is accurate and up-to-date
7. **PRE key security** – Vault encryption keys are managed securely off-chain (no unauthorized decryption)
8. **Vault honesty** – Vaults honor title transfer approvals recorded in `TrustSPV` (custody agreements, legal recourse)
9. **Conditional claim enforcement** – Legal system enforces vault obligations to honor NFT-backed title transfer requests

### Trust Layers

**Fully On-Chain Trust** (cryptographically enforced):
- Beneficial ownership (NFT transfers)
- Guardian M-of-N approval coordination
- Protocol fee collection

**Hybrid Trust** (on-chain + off-chain coordination):
- Title transfer approval (`TrustSPV` records vault approval, but physical custody requires off-chain coordination)
- Tokenization (Guardian approves on-chain, but vault confirms physical allocation off-chain)
- Inventory reconciliation (on-chain NFT count + encrypted records, off-chain physical audits)

**Off-Chain Trust** (legal/operational):
- Physical custody (vaults actually hold the gold)
- PRE key management (vaults protect encryption keys)
- Regulatory compliance (users truthful in KYC, vaults honor custody agreements)

### Attack Surface

The multi-contract, multi-vault architecture increases attack surface:
- **12+ contracts** – Each is a potential vulnerability point (compared to single-contract systems)
- **Per-vault collections** – Bug in factory pattern could affect all vault NFT contracts
- **PRE encryption** – Vulnerability in encryption implementation exposes untokenized inventory
- **Cross-contract calls** – Reentrancy, state inconsistencies, dependency failures
- **Guardian coordination** – Compromising M addresses (3-of-5 for most actions, 4-of-5 for upgrades) enables protocol-wide attacks

**Mitigation**: Extensive testing, formal verification (where feasible), audits, bug bounties, phased deployment, Guardian address distribution across jurisdictions, insurance.

No single component is fully trustless. The architecture makes trust dependencies explicit, minimizes their scope where possible, and provides legal/operational recourse where blockchain cannot enforce.
