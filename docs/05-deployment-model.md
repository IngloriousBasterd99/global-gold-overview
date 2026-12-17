# Deployment Model

## Deployment Sequencing

The system consists of 12+ interconnected contracts deployed in a specific sequence to establish dependencies correctly. The system was deployed in stages to minimize risk and enable testing at each layer.

### Stage 1: Testnet Deployment (Base Sepolia)

**Phase 1: Core Infrastructure**
1. **GlobalGoldCompliance** deployed (UUPS proxy, inherits Guardian)
2. **GlobalGoldEmergencyPause** deployed (UUPS proxy, inherits Guardian)
3. **Guardian addresses** configured (5 addresses with role assignments):
   - 3-of-5 threshold for minting/burning/tokenization
   - 4-of-5 threshold for upgrades and vault registration
   - 2-of-5 threshold for emergency pause

**Phase 2: Registry System**
4. **AssetTypeRegistry** deployed (UUPS proxy, inherits Guardian)
5. **ProtocolFeeRegistry** deployed (UUPS proxy, inherits Guardian)
6. **VaultRegistry** deployed (UUPS proxy, inherits Guardian)
   - Includes factory logic for per-vault NFT collection deployment
7. **VaultClientRegistry** deployed (UUPS proxy, inherits Guardian)
8. **VaultInventoryRecord** deployed (UUPS proxy, inherits Guardian)
   - Supports Proxy Re-Encryption (PRE) for untokenized inventory

**Phase 3: Trust/SPV Layer**
9. **TrustSPV** deployed (UUPS proxy, inherits Guardian)
   - Must be deployed before token contracts (NFT burn checks title approval)

**Phase 4: Token Infrastructure**
10. **TransferLogger** deployed
11. **AllocationManager** deployed (UUPS proxy, inherits Guardian)

**Phase 5: Token Contracts**
12. **GlobalGoldUSG** deployed (UUPS proxy, inherits Guardian, ERC-20)
13. **GlobalGoldGoldBar Factory** deployed (UUPS proxy, inherits Guardian)
    - Factory pattern: does **not** deploy vault collections immediately
    - Vault collections are deployed via `VaultRegistry.registerVault()` per-vault

**Circular Dependency Resolution:**
- **Problem**: Token contracts need registry addresses, but registries need token addresses
- **Solution**: Deploy with placeholder addresses, then use post-deployment initialization:
  1. Deploy all contracts with `address(0)` for interdependencies
  2. Call `initialize()` or `setRegistryAddresses()` after all contracts deployed
  3. Guardian approves address linking (4-of-5 for post-deployment configuration)

**Phase 6: First Vault Collection Deployment (Factory Test)**

14. **Register Vault "Test Vault Alpha"** via `VaultRegistry.registerVault()` (4-of-5 guardians)
    - Factory deploys dedicated ERC-721 collection: "Test Vault Alpha Gold Bars"
    - Collection name: "Test Vault Alpha Gold Bars"
    - Collection symbol: "TVA-AU"
    - Vault operator address configured
    - Vault fee structure configured (separate from protocol fees)

**Phase 7: PRE Encryption Testing**

15. **Generate PRE keys** (off-chain) – Vault generates public/private key pair
16. **Add encrypted untokenized inventory** (on-chain) – Vault submits encrypted bar records to `VaultInventoryRecord` (Tier 0)
17. **Generate re-encryption keys** (off-chain) – Vault creates auditor re-encryption keys
18. **Test auditor decryption** – Auditor decrypts Tier 0 records using re-encryption keys

**Validation:**

- **Multi-contract coordination**:
  - Minting checks `GlobalGoldCompliance`, `VaultClientRegistry`, `VaultInventoryRecord`, `TrustSPV`
  - Burning checks `TrustSPV` title approval before executing
  - Emergency pause propagates across all contracts
- **Guardian approval flows**:
  - Tested 3-of-5 approval for minting/burning
  - Tested 4-of-5 approval for upgrades and vault registration
  - Tested 2-of-5 emergency pause
  - Tested approval/disapproval voting and threshold dynamics
- **Factory pattern**:
  - Deployed 3 test vault collections
  - Verified independent branding and metadata
  - Tested per-vault fee collection
- **PRE privacy layer**:
  - Encrypted 100+ test bar records (Tier 0)
  - Generated re-encryption keys for 3 test auditors
  - Verified decryption without exposing vault master key
  - Tested tokenization (Tier 0 → Tier 1 with metadata reveal)
- **TrustSPV title transfer**:
  - Tested vault approval before burn
  - Tested burn revert when title not approved
  - Tested redemption flow (title approval → burn → delivery)
- **Upgrade mechanism**:
  - Tested UUPS upgrade with dummy implementation
  - Verified 4-of-5 Guardian approval + 48-hour time-lock

**Issues found:**

- **Gas cost for encrypted inventory writes** – Storing encrypted records on-chain was more expensive than expected (optimized storage layout)
- **Cross-contract reentrancy** – `VaultInventoryRecord` update during mint could be reentered (added nonReentrant modifiers)
- **Factory collection naming conflicts** – Two vaults with same name could collide (added uniqueness check)
- **PRE key rotation complexity** – Re-encryption key management was operational burden (documented procedures, no on-chain fix)
- **TrustSPV approval coordination** – Vault operators needed clear UX for title approval (improved off-chain tooling)

### Stage 2: Mainnet Deployment (Base L2)

After 6 weeks on testnet with full integration testing, multi-vault factory testing, PRE encryption validation, and title transfer coordination:

**Deployment executed in same phased order as testnet:**
1. Core infrastructure (Compliance, EmergencyPause)
2. Registry system (5 contracts including VaultRegistry with factory logic)
3. Trust/SPV layer (TrustSPV - required before token contracts)
4. Token infrastructure (TransferLogger, AllocationManager)
5. Token contracts (GlobalGoldUSG ERC-20, GlobalGoldGoldBar Factory)
6. First vault registration (triggers factory deployment of per-vault NFT collection)

**Configuration:**
- All contracts initialized with same 5 guardian addresses:
  - **Guardian role assignments**:
    - Minting/burning/tokenization: 3-of-5
    - Upgrades/vault registration: 4-of-5
    - Emergency pause: 2-of-5
    - Emergency unpause: 3-of-5 (time-locked)
- Contract interdependencies linked via post-deployment initialization (4-of-5 Guardian approval)
- Initial asset types registered: Gold Bar 99.99%, Gold Bar 99.9%, Gold Coin 99.99%
- **First vault registered**: "Brinks London" (4-of-5 guardians)
  - Factory deploys "Brinks Gold Bars" (ERC-721)
  - Collection symbol: "BRINKS-AU"
  - Vault operator address: Brinks representative
  - Vault fee structure: 0.5% annual storage + 0.2% redemption
  - Protocol fee structure: 0.1% tokenization (Guardian-controlled)
- Initial compliance approvals (50 addresses, pilot cohort)

**PRE Key Management (Off-Chain):**
- Brinks vault generates PRE public/private key pair
- Re-encryption keys provided to 2 independent auditors
- Key management procedures documented for vault operators
- Emergency key rotation procedures established

**Pre-launch checks:**

- All 12+ contract addresses verified on Basescan
- Source code uploaded and verified for all contracts
- Guardian approval thresholds validated across all contracts and action types
- Cross-contract integrations tested:
  - NFT minting checks `GlobalGoldCompliance`, `VaultClientRegistry`, `VaultInventoryRecord`
  - NFT burning checks `TrustSPV.isTitleApproved()` before execution
  - Emergency pause propagates across all token contracts
  - Encrypted inventory (Tier 0) transitions to public NFT metadata (Tier 1) during tokenization
- Off-chain monitoring connected:
  - Event indexing for all contracts
  - Guardian approval coordination tracking
  - PRE encryption integrity monitoring
  - Title transfer approval tracking (`TrustSPV`)
  - Per-vault inventory reconciliation
- Factory pattern validated:
  - Test vault registration (deployed "Test Vault Beta" collection)
  - Verified independent branding and metadata
  - Tested per-vault fee collection vs protocol fee collection
- PRE encryption validated:
  - 10 test encrypted records submitted to `VaultInventoryRecord` (Tier 0)
  - Auditors successfully decrypted using re-encryption keys
  - Tokenization revealed metadata as expected

**Initial supply:** Zero NFTs, zero ERC-20 tokens. No assets tokenized until first user completed KYC, vault confirmed allocation, and guardians approved tokenization.

### Stage 3: First Tokenization

Two weeks after deployment (allowing time for vault to acquire and encrypt inventory):

**Phase 1: Vault Adds Untokenized Inventory**

1. **Brinks acquires gold bar** (off-chain) – 400oz bar, serial BRK-2025-00001, Perth Mint refiner
2. **Brinks encrypts bar record** (off-chain) – Uses PRE public key
3. **Brinks submits encrypted record** (on-chain) – Writes to `VaultInventoryRecord` as Tier 0 (Untokenized)
   - Record is on-chain but unreadable without decryption key
   - Auditors can verify record exists but not its contents
4. **Inventory tracked privately** – Bar is in vault but not publicly visible

**Phase 2: User Requests Allocation**

5. **User completed KYC** (off-chain) – Identity verification, sanctions screening
6. **User pays Brinks** (off-chain) – Bank transfer for bar cost + vault fees
7. **Brinks approves user** (on-chain) – Adds user to `VaultClientRegistry` for "Brinks London" vault
8. **Compliance approves user** (on-chain) – Adds user to `GlobalGoldCompliance` (Guardian submission)

**Phase 3: Tokenization (Guardian-Approved)**

9. **Brinks operator selects bar** (off-chain) – Chooses encrypted record BRK-2025-00001 for this user
10. **Guardian proposes tokenization** (on-chain) – Submits request:
    - Vault collection: "Brinks Gold Bars"
    - Recipient: user address
    - Inventory record: BRK-2025-00001 (Tier 0)
    - NFT metadata: { serial: "BRK-2025-00001", weight: 12441.4g, refiner: "Perth Mint", purity: 0.9999 }
11. **Guardians approve** (on-chain) – 3 of 5 submit approvals
12. **NFT mints automatically** (on-chain) – When threshold reached:
    - NFT minted in "Brinks Gold Bars" collection (tokenId #1)
    - `VaultInventoryRecord` moves BRK-2025-00001 from Tier 0 → Tier 1
    - Bar details become public via NFT metadata
    - Protocol fee (0.1%) collected
    - Vault fee (0.5% annual pro-rated) collected
13. **User receives NFT** (beneficial ownership) – User now owns conditional claim to bar BRK-2025-00001

**Validation:**

This validated the end-to-end flow:
- **Untokenized → Tokenized** – Privacy layer (Tier 0 encrypted) to public transparency (Tier 1 NFT)
- **Guardian coordination** – 3-of-5 approval across multiple guardian addresses
- **Multi-contract integration** – Checks across `GlobalGoldCompliance`, `VaultClientRegistry`, `VaultInventoryRecord`
- **Dual fee collection** – Protocol fees (Guardian-controlled) + Vault fees (vault-controlled) collected separately
- **Factory pattern** – First NFT minted in per-vault collection ("Brinks Gold Bars #1")

**First on-chain inventory:**
- Brinks London: 1 NFT (Tier 1), 9 encrypted records (Tier 0), 0 redeemed (Tier 2)
- Total supply: 1 NFT representing 400oz gold bar

### Stage 4: Scaling (First 6 Months)

**Multi-Vault Expansion:**
- **3 additional vaults registered** (Guardian 4-of-5 approvals):
  - "Loomis Singapore" (factory deployed "Loomis Gold Bars" collection)
  - "Malca-Amit Zurich" (factory deployed "Malca-Amit Gold Bars" collection)
  - "Brinks New York" (factory deployed "Brinks NY Gold Bars" collection)
- Each vault operates independently with own:
  - NFT collection branding
  - Fee structures
  - Operator addresses
  - Encrypted untokenized inventory (Tier 0)

**User Growth:**
- 500+ users onboarded across 4 vaults
- Compliance approvals batched weekly (50-100 addresses per batch)
- `VaultClientRegistry` tracks per-vault client relationships

**Inventory:**
- **Untokenized (Tier 0)**: 500+ encrypted bar records across 4 vaults
- **Tokenized (Tier 1)**: 150+ NFTs representing physical bars (combined across all vault collections)
- **Redeemed (Tier 2)**: 20+ bars delivered (burned NFTs)

**Physical Backing:**
- 60kg+ gold allocated across 4 vaults
- Quarterly physical audits with PRE re-encryption keys for auditor verification

**Redemptions:**
- 20+ title transfers approved via `TrustSPV`
- Average 3-day coordination time (vault approval → guardian burn → physical delivery)
- No title transfer disputes (all redemptions honored)

**Operational Stats:**
- 2,000+ Guardian approvals submitted across 12+ contracts
- 95% of tokenizations completed within 48 hours (guardian coordination latency)
- 0 emergency pauses required
- 0 contract upgrades required (original implementations stable)

**Fee Collection:**
- Protocol fees (0.1% tokenization): $15,000 collected
- Vault fees (0.5% annual storage): $45,000 collected (distributed per-vault)
- Dual fee system validated (no double-counting or conflicts)

**Issues Encountered:**
- **PRE key rotation** – One vault needed to rotate keys after security review (re-encrypted 50+ records)
- **Guardian coordination latency** – Average 36-hour approval time for tokenizations (acceptable but slower than hoped)
- **Cross-vault user confusion** – Users didn't understand why they couldn't transfer Brinks NFTs to Loomis collection (educational materials added)

## Upgrade Considerations

### When to Upgrade

Upgrades are triggered by:

1. **Security patches** – Bugs discovered in implementation
2. **Feature additions** – New compliance requirements, new token types
3. **Gas optimization** – Reducing transaction costs
4. **Regulatory changes** – Adapting to new legal frameworks

### Upgrade Process

All upgrades follow the same process:

1. **Development** – New implementation written and tested on testnet
2. **Audit** – Third-party security review (if material changes)
3. **Proposal** – Guardian submits `upgradeTo(newImplementation)` transaction
4. **Time-lock** – 48-hour delay begins, public notification posted
5. **Review period** – Stakeholders can examine new implementation (verified on Polygonscan)
6. **Objection window** – If concerns arise, Guardian can cancel upgrade
7. **Execution** – After time-lock, upgrade automatically applies (or Guardian finalizes)

### State Compatibility

New implementations must:

- Preserve storage layout (same variable order and types)
- Add new variables at the end (not in the middle)
- Use storage gaps if future expansion is anticipated

**Testing:**

- Deploy new implementation on testnet
- Copy mainnet state to testnet (via RPC or fork)
- Execute upgrade on testnet
- Validate all functions still work

### Rollback Strategy

If an upgrade introduces a bug:

1. **Pause contracts** (immediately, via Guardian)
2. **Deploy rollback implementation** (previous version)
3. **Execute emergency upgrade** (shorter time-lock, requires all signers)
4. **Unpause contracts**

This is why the previous implementation is never deleted—it serves as a rollback target.

## Operational Controls

### Guardian Approval System

The token contract inherits Guardian functionality with 5 authorized guardian addresses requiring 3-of-5 approvals:

**Guardian address controllers:**

- Two from the development team (geographically separated)
- One from the custodian (compliance officer)
- One legal counsel
- One independent security advisor

**Operational discipline:**

- All action submissions require written justification (logged off-chain)
- Guardian approvals are submitted from hardware wallets
- Large mints (>1kg gold equivalent) require additional custodian confirmation beyond guardian approvals
- Emergency actions (pauses) trigger immediate escalation (phone calls, not just messaging)
- All approval activity is monitored via on-chain events

### Daily Operations

**Whitelist updates:**

- Batch processed daily at 00:00 UTC
- Compliance team exports approved addresses
- Guardian submits batch transaction
- Transaction waits for checkpoint finality before notifying users

**Minting:**

- Users submit mint requests via UI
- Requests queue in off-chain database
- Once per business day, custodian confirms allocations
- Guardian mints in batch (one transaction per user or single batch transaction)
- Users notified once checkpointed

**Burning:**

- Users submit redemption requests via UI
- Guardian burns tokens immediately (prevents double-spend)
- Custodian processes redemption within 3 business days
- User receives physical metal or unallocated credit

### Monitoring and Alerting

The system monitors:

1. **Contract events** – All mints, burns, transfers, whitelist changes
2. **Supply reconciliation** – On-chain supply vs. custodian reports (daily check)
3. **Large transactions** – Transfers >100 tokens trigger alerts
4. **Guardian actions** – Any mint, burn, pause, or upgrade triggers notification
5. **Checkpoint latency** – Alert if no Ethereum checkpoint for >60 minutes
6. **Gas price spikes** – Alert if Polygon gas exceeds threshold (may delay batches)

**Alert channels:**

- PagerDuty for critical alerts (pause, large mints, supply discrepancy)
- Slack for routine alerts (daily reconciliation passed)
- Email for audit logs (all Guardian actions)

### Incident Response

**Scenario: Contract exploit detected**

1. Guardian pauses contracts (minutes)
2. Incident response team convenes (phone/video)
3. Assess scope: which functions affected, are user funds at risk
4. Develop fix: patch implementation or manual intervention
5. Deploy fix (emergency upgrade process)
6. Unpause contracts
7. Post-mortem: document root cause, prevention measures

**Scenario: Custodian insolvency**

1. Pause contracts (prevent further redemptions)
2. Engage legal counsel (bankruptcy proceedings)
3. Communicate with token holders (transparent disclosure)
4. Await legal resolution (pro-rata distribution)
5. Consider migration to new custodian (requires new contract deployment or upgrade)

**Scenario: Guardian addresses compromised**

1. If fewer than M addresses compromised: immediately remove compromised guardians, add new ones (requires approval from remaining honest guardians)
2. If M or more addresses compromised before detection: attacker can approve malicious actions
3. If unauthorized mint detected: pause contracts (via remaining honest guardians if possible), assess damage
4. No way to undo past mints without hard fork (unlikely to be supported by Polygon)
5. Legal action against attackers (law enforcement)

**Prevention:** Hardware wallets, geographic distribution, regular key rotation, monitoring for suspicious approval patterns

## Auditability

### On-Chain Auditability

All contract state and history is public:

- Total supply (queryable via `totalSupply()`)
- Individual balances (queryable via `balanceOf(address)`)
- Whitelist status (queryable via `isWhitelisted(address)`)
- Guardian address (queryable via `guardian()`)

All state changes emit events, which are indexed by:

- Internal monitoring system (PostgreSQL + event indexer)
- Public block explorers (Polygonscan)
- Third-party analytics (Dune, The Graph)

### Off-Chain Auditability

The custodian provides:

- Monthly reconciliation reports (serial numbers, weights, storage locations)
- Quarterly audits by third-party assayers
- Insurance documentation

These are shared with:

- Guardian signers (full access)
- Regulators (upon request)
- Token holders (summary reports, not individual bar details)

### Compliance Reporting

For regulatory compliance, the system generates:

1. **Minting report** – Who received tokens, when, how much
2. **Redemption report** – Who redeemed, when, physical delivery details
3. **Whitelist changelog** – Addresses added/removed, timestamps
4. **Supply reconciliation** – On-chain supply vs. custodied gold, daily snapshots

These reports are generated automatically from on-chain events and off-chain custodian data.

## Key Management

### Guardian Address Keys

Each guardian address controller holds a private key. Keys are stored using:

- **Hardware wallets** (Ledger, Trezor) for all guardian addresses
- **Geographic distribution** (controllers in different countries)
- **Organizational separation** (no single organization controls M addresses)

**Backup:**

- Each controller has a recovery seed phrase (physical backup, stored in secure location)
- M-of-N approval threshold means up to N-M keys can be lost without losing governance capability
- If keys are lost, remaining guardians can approve adding replacement guardian addresses
- If M or more keys are lost simultaneously, governance is permanently disabled (extinction scenario)

### User Keys

Users are responsible for their own key management. The system does not offer account recovery.

**Risks:**

- Lost keys = lost access (tokens remain on-chain but inaccessible)
- Stolen keys = stolen tokens (no reversal mechanism)

**Mitigations:**

- Educational materials (key security best practices)
- Support for custodial wallets (exchanges, custodians)
- Future: multisig support for individual users (not yet implemented)

## Cost Analysis

### Gas Costs (Polygon PoS)

- **Mint:** ~100,000 gas (~$0.02 at 30 gwei, $1 MATIC)
- **Burn:** ~80,000 gas (~$0.016)
- **Transfer:** ~65,000 gas (~$0.013)
- **Whitelist add:** ~50,000 gas (~$0.01)
- **Batch whitelist (100 addresses):** ~3,000,000 gas (~$0.60)

These costs are negligible compared to the value of gold being tokenized (1g gold ≈ $70).

### Off-Chain Costs

- **Compliance service:** Staffing, KYC provider fees
- **Custodian fees:** Storage, insurance, handling (0.5% annually)
- **Monitoring infrastructure:** Servers, alerting, indexing (~$500/month)
- **Audits:** Annual security audit (~$50k), quarterly financial audit (~$20k)

Total operational cost: ~2-3% annually of assets under management.

## Scalability

### Current Limits

- **Whitelist size:** ~10,000 addresses (gas cost for batch operations becomes expensive beyond this)
- **Transaction throughput:** Polygon can handle ~200 TPS, but the system rarely exceeds 10 TPS
- **Total supply:** No hard cap, limited only by custodied gold

### Future Scaling

If the system grows beyond current limits:

1. **Whitelist sharding** – Multiple whitelist contracts, split by region or user cohort
2. **Layer 2 scaling** – Deploy on Polygon zkEVM or other L2 for lower costs
3. **Multi-chain** – Deploy on Ethereum L1, Arbitrum, Optimism for diversification
4. **Decentralized custodian** – Use a network of custodians, each backing a portion of supply

None of these are currently required, but the architecture was designed to support them.

## Lessons from Deployment

1. **Testnet is mandatory** – Even for "simple" token contracts, testnet caught critical issues (gas optimization, event indexing)

2. **Multisig coordination is slow** – Getting 3 signatures takes hours to days. Automated some signers with HSMs, but still requires human review. For high-frequency operations, consider threshold signatures or MPC.

3. **Checkpoint finality matters** – Initially did not wait for checkpoints, led to user confusion when reorgs happened. Now all critical operations wait for Ethereum finality.

4. **Monitoring is not optional** – On day 3 of production, a bug in the event indexer caused missed alerts. Could have been catastrophic if a real issue occurred. Redundant monitoring is essential.

5. **Upgrades are scary** – Even with time-locks and audits, every upgrade carries risk. Prefer not to upgrade unless absolutely necessary. Design for stability over flexibility.

6. **Gas costs are unpredictable** – Polygon gas prices spiked during NFT mints, delaying our batch operations. Now monitor gas prices and delay non-urgent transactions during spikes.

7. **User education is hard** – Many users do not understand blockchain. Spent significant effort on UI/UX to hide complexity. But still get support requests about "lost" transactions (just pending) or "frozen" balances (not whitelisted).

8. **Legal is slower than code** – Technical deployment was ready months before legal cleared the terms of service and custody agreements. Plan for legal timelines.
