# Contract Design

## Design Philosophy

The Global Gold protocol consists of 12+ smart contracts organized into four layers: core infrastructure, registry system, token layer, and trust/SPV integration. Nearly all contracts inherit from Guardian (or GuardianUpgradeable), creating a coordinated multi-signature authorization system across the entire protocol.

The goal is to maximize transparency and minimize trust surface area, within the constraints of a permissioned, multi-vault tokenization system.

The Guardian pattern is used as an **authorization primitive inherited into each contract**, not as an external multisig. This allows multi-party approval logic to be enforced directly at the contract level, with all authorization state transparent and auditable on-chain.

## Contract Architecture

```
Core Layer (Guardian-protected)
├── GlobalGoldCompliance (KYC/AML)
└── GlobalGoldEmergencyPause (Circuit breaker)

Registry Layer (Guardian-protected)
├── AssetTypeRegistry (Gold types, purity grades)
├── VaultRegistry (Multi-vault coordination)
├── VaultClientRegistry (Client relationships)
├── VaultInventoryRecord (Two-tier inventory)
└── ProtocolFeeRegistry (Fee structures)

Token Layer (Guardian-protected)
├── GlobalGoldGoldBar (ERC-721 NFT)
├── GlobalGoldUSG (ERC-20 stablecoin)
├── AllocationManager (Vesting)
└── TransferLogger (Audit trail)

Trust/SPV Layer (Guardian-protected)
└── TrustSPV (Legal entity integration)
```

All contracts use the same set of guardian addresses, but each can have action-specific approval thresholds.

Key principles:

1. **Explicit over implicit** – Permissions are checked explicitly, not assumed
2. **Fail-safe defaults** – If a check fails, the transaction reverts (no silent failures)
3. **Minimal state** – Store only what must be on-chain
4. **Event-driven auditability** – All state changes emit events for off-chain indexing
5. **Reorg-aware** – Design assumes pre-checkpoint blocks may reorg

## Core Contracts

### Core Infrastructure

#### GlobalGoldCompliance

KYC/AML verification system inherited by all token contracts.

**Key functions:**
- `approveUser(address)` - Approve address for transfers (guardian-protected)
- `rejectUser(address, uint8 reasonCode)` - Reject with reason code
- `isApprovedForUSGTransfer(address)` - Query approval status
- `batchApprove(address[])` - Gas-efficient bulk approvals

All token transfers check this contract before execution.

#### GlobalGoldEmergencyPause

Protocol-wide circuit breaker for emergency situations.

**Key functions:**
- `pause()` - Instant pause (guardian-protected, can execute out-of-order)
- `unpause()` - Time-locked recovery
- `isPaused()` - Query pause status
- `whenNotPaused` - Modifier used across all contracts

### Registry System

#### VaultRegistry

Manages multiple independent physical vault locations, each with its own branded NFT collection deployed via factory pattern.

**Key data:**
- Vault name, location, jurisdiction
- Per-vault NFT collection addresses (e.g., "Brinks Gold Bars", "Loomis Gold Bars")
- Vault operator addresses (authorized to manage vault operations)
- Trust/SPV legal entity linkages
- Capacity and usage tracking
- Certification and audit records
- Vault-specific fee structures (vault-controlled, separate from protocol fees)

**Vault Registration Flow (Factory Pattern):**

1. Guardian proposes new vault registration (on-chain)
2. 4-of-5 guardian addresses approve (high threshold for adding vaults)
3. Factory deploys new ERC-721 contract with vault-specific:
   - Collection name (e.g., "Brinks Gold Bars")
   - Collection symbol (e.g., "BRINKS-AU")
   - Base URI for metadata
   - Vault operator address
4. Vault address is registered in `VaultRegistry`
5. Vault operator can now manage inventory and tokenization

**Vault Independence:**
- Each vault controls its own fee structure (recorded in vault-specific registry)
- Each vault manages its own inventory (separate `VaultInventoryRecord` entries)
- Each vault's NFT collection is independent (no cross-vault transfers in v1.5)

All vault operations (registration, operator changes, capacity updates, fee changes) require guardian approval.

#### VaultInventoryRecord

Two-tier inventory tracking system bridging physical and tokenized assets with **Proxy Re-Encryption (PRE)** privacy layer.

**Tiers:**
- **Tier 0 (Untokenized)** - Physical gold in vault, not yet tokenized, **ENCRYPTED on-chain**
- **Tier 1 (Tokenized)** - Physical gold backing NFTs, **PUBLIC on-chain**
- **Tier 2 (Redeemed)** - Assets delivered, removed from circulation, **PUBLIC on-chain**

**Privacy Model (PRE):**

Untokenized inventory is encrypted using Proxy Re-Encryption to protect vault competitive intelligence:

1. **Vault encrypts bar record** (off-chain) – Uses PRE public key to encrypt:
   - Bar serial number
   - Weight (grams)
   - Refiner name
   - Purity grade
   - Acquisition date
2. **Vault submits encrypted record** (on-chain) – Writes to `VaultInventoryRecord` as Tier 0
   - Record is on-chain but unreadable without decryption key
   - Auditors can see record exists but not its contents
3. **Re-encryption for auditors** (off-chain) – Vault generates re-encryption keys for authorized auditors
   - Auditor can decrypt specific records without vault exposing master key
   - Re-encryption keys are revocable
4. **Tokenization reveals** (on-chain) – When bar is minted as NFT, metadata becomes fully public
   - `VaultInventoryRecord` moves bar from Tier 0 → Tier 1
   - NFT metadata includes all bar details (no longer encrypted)

**Invariant Enforcement:**
- Only Tier 0 (Untokenized) assets can be tokenized
- Only Tier 1 (Tokenized) assets can be redeemed
- Tier 2 (Redeemed) assets cannot be retokenized (prevents double-spend)

**Key Functions:**
- `addUntokenizedInventory(bytes encryptedRecord)` - Vault adds encrypted bar record (guardian-protected)
- `tokenizeInventory(uint256 recordId, uint256 tokenId)` - Move Tier 0 → Tier 1 during minting (guardian-protected)
- `redeemInventory(uint256 tokenId)` - Move Tier 1 → Tier 2 during burn (guardian-protected)
- `getInventoryCount(uint8 tier)` - Query per-vault inventory by tier (public)
- `getEncryptedRecord(uint256 recordId)` - Retrieve encrypted untokenized record (public, but encrypted)

#### ProtocolFeeRegistry

Protocol-level fee management (Guardian-controlled, separate from vault fees).

**Fee Structure:**
- **Protocol fee** – Percentage applied to tokenization, redemption, or transfers (Guardian-controlled)
- **Fee destination** – Address where protocol fees accumulate
- **Per-action fee rates** – Different fees for minting, burning, transfers

**Key Functions:**
- `setProtocolFee(uint8 feeType, uint256 basisPoints)` - Update protocol fee rates (guardian-protected)
- `setFeeDestination(address dest)` - Update protocol fee recipient (guardian-protected)
- `getProtocolFee(uint8 feeType)` - Query current protocol fee rates (public)

**Important**: Protocol fees are **separate from vault fees**. Vault fees are controlled by vault operators and recorded in per-vault registries.

### Token Contracts

#### GlobalGoldGoldBar (NFT) - Factory Pattern

ERC-721 NFT representing individual physical gold bars. The system uses a **factory pattern** to deploy a separate NFT collection for each vault.

**Factory Deployment:**
- Each vault gets its own ERC-721 contract (e.g., "Brinks Gold Bars", "Loomis Gold Bars")
- Factory is triggered by `VaultRegistry` during vault registration (guardian-approved)
- Each vault collection operates independently with vault-specific branding

**Key features (per-vault collection):**
- Per-vault branding and metadata (collection name, symbol, base URI)
- Serial number and weight tracking in NFT metadata
- Linked to `VaultInventoryRecord` for physical backing verification
- Compliance-gated transfers (checks `GlobalGoldCompliance` and `VaultClientRegistry`)
- Guardian-protected minting (requires M-of-N approval) **plus** vault operator approval
- Each NFT represents specific bar with unique serial number, weight, refiner, purity

**Metadata Structure (per NFT):**
```json
{
  "name": "Brinks Gold Bar #42",
  "description": "400oz gold bar held in Brinks vault, London",
  "serial_number": "BRK-2025-00042",
  "weight_grams": 12441.4,
  "weight_oz": 400.0,
  "refiner": "Perth Mint",
  "purity": 0.9999,
  "vault_id": "brinks-london",
  "allocation_date": "2025-01-15"
}
```

**No Cross-Vault Transfers (v1.5):**
- NFTs cannot move between vault collections (e.g., Brinks → Loomis)
- Physical bar movement requires off-chain coordination and retokenization

#### GlobalGoldUSG (ERC-20)

USD-Gold stablecoin backed by tokenized gold assets.

**Key features:**
- Compliance-gated transfers (both sender and recipient must be approved)
- Emergency pause integration
- Transfer logging for audit trail
- Guardian-protected minting/burning
- Allocation management for vesting

### Trust/SPV Layer

#### TrustSPV (Conditional Claims and Title Transfer)

The `TrustSPV` contract separates **beneficial ownership** (on-chain NFT) from **legal title** (physical custody rights).

**Problem**: Blockchain can record NFT ownership instantly, but physical custody handover requires off-chain coordination:
- KYC/AML verification
- Insurance updates
- Shipping logistics
- Vault approval

**Solution**: NFTs represent **conditional claims** that require vault approval for title transfer.

**Key Concepts:**

- **Beneficial owner** – Address holding the NFT (instant, on-chain transfer)
- **Title holder** – Legal entity with physical custody rights (vault-approved, off-chain coordination)
- **Title transfer approval** – Vault explicitly approves physical custody handover via on-chain transaction

**Title Transfer Flow:**

1. **User owns NFT** (beneficial ownership) – Can transfer NFT freely to other whitelisted addresses
2. **User requests title transfer** (on-chain) – Submits request to `TrustSPV` for physical custody
3. **Vault reviews request** (off-chain) – Verifies:
   - User KYC/AML status
   - Physical delivery logistics (shipping address, insurance)
   - Outstanding vault fees paid
   - Regulatory compliance
4. **Vault approves title transfer** (on-chain) – Vault operator submits approval to `TrustSPV`
5. **Title transfer recorded** (on-chain) – User now has both beneficial ownership (NFT) and title approval
6. **Physical delivery** (off-chain) – Vault ships bar or arranges pickup

**Redemption (Burn) Flow:**

For redemption, the title transfer must be approved **before** NFT burn:

1. User owns NFT and requests redemption
2. Vault approves title transfer (Step 4 above)
3. Guardian approves NFT burn (3-of-5)
4. NFT burns, `VaultInventoryRecord` moves Tier 1 → Tier 2
5. Vault delivers physical gold (off-chain)

**Critical Invariant**: NFT burn **requires** prior vault title transfer approval. This prevents:
- **User claiming physical gold while retaining NFT** (double-spend)
- **Vault burning NFT without approving custody handover** (theft)

**Key Functions:**
- `requestTitleTransfer(uint256 tokenId, address vault)` - User requests custody handover (anyone can call)
- `approveTitleTransfer(uint256 tokenId, address beneficiary)` - Vault approves title transfer (vault operator only)
- `revokeTitleTransfer(uint256 tokenId)` - Vault revokes approval if conditions not met
- `getTitleStatus(uint256 tokenId)` - Query whether title transfer is approved (public)

**Why This Matters:**
- NFT ownership ≠ automatic physical custody
- Vaults have legal/regulatory obligations that blockchain cannot enforce
- System provides on-chain audit trail of both ownership layers
- Users trust vaults to honor approved title transfers (custody agreements, legal recourse)

#### Authorization Model

Every transfer checks:

1. **Sender is whitelisted** – Revert if not
2. **Recipient is whitelisted** – Revert if not
3. **Contract is not paused** – Revert if paused

This is enforced in the internal `_transfer` function, which all public transfer methods call. There is no way to bypass this check.

#### Minting (Tokenization: Untokenized → NFT)

Minting requires guardian approval through the inherited Guardian system and vault coordination:

**Flow (per-vault collection):**

1. **Vault adds untokenized bar** (on-chain) – Submits encrypted bar record to `VaultInventoryRecord` (Tier 0)
2. **User requests allocation** (off-chain) – Submits KYC, pays vault for bar allocation
3. **Compliance approves user** (on-chain) – Adds user to `GlobalGoldCompliance` and `VaultClientRegistry`
4. **Vault operator selects bar** (off-chain) – Chooses specific untokenized bar for this user
5. **Guardian proposes tokenization** (on-chain) – Submits mint request:
   - Vault collection address
   - Recipient address (user)
   - Untokenized inventory record ID
   - NFT metadata (serial, weight, refiner, purity)
6. **Guardian approval threshold met** (on-chain) – 3-of-5 guardians approve
7. **NFT mints automatically** (on-chain) – When threshold met:
   - NFT is minted in vault-specific collection
   - `VaultInventoryRecord` moves bar from Tier 0 (Untokenized) → Tier 1 (Tokenized)
   - Bar details become public via NFT metadata
   - Protocol fees (if any) are collected
   - Vault fees (if any) are collected
8. **User receives NFT** (beneficial ownership) – User now owns conditional claim to specific bar

**Authorization checks:**

```
// Pseudocode - actual implementation in Guardian base contract
function submitTokenizationRequest(
    address vaultCollection,
    address recipient,
    uint256 inventoryRecordId,
    string metadata
) external onlyOwner {
    require(GlobalGoldCompliance.isApproved(recipient), "Recipient not compliant");
    require(VaultClientRegistry.isApproved(vaultId, recipient), "Not vault client");
    require(!paused, "Contract paused");
    require(VaultInventoryRecord.getTier(inventoryRecordId) == 0, "Not untokenized");
    
    // Submit for guardian approval
    _submitAction(TOKENIZE_ACTION, [vaultCollection, recipient, inventoryRecordId], metadata);
}

// Executed automatically when threshold met
function _executeTokenization(
    address vaultCollection,
    address recipient,
    uint256 inventoryRecordId,
    string metadata
) internal {
    // Mint NFT in vault-specific collection
    GlobalGoldGoldBar(vaultCollection).mint(recipient, metadata);
    
    // Update inventory tier
    VaultInventoryRecord.updateTier(inventoryRecordId, 0, 1); // Tier 0 → Tier 1
    
    // Collect fees
    ProtocolFeeRegistry.collectTokenizationFee(recipient);
    VaultFeeRegistry.collectVaultFee(vaultId, recipient);
    
    emit Tokenization(vaultCollection, recipient, inventoryRecordId);
}
```

**Key properties:**

- **Recipient must be whitelisted** in both `GlobalGoldCompliance` and `VaultClientRegistry`
- **Untokenized inventory must exist** – Tier 0 record must exist in `VaultInventoryRecord`
- **Tokenization requires M-of-N guardian approvals** (3-of-5)
- **Privacy reveals** – Bar details move from encrypted (Tier 0) to public (NFT metadata)
- **Dual fee collection** – Protocol fees (Guardian-controlled) + Vault fees (vault-controlled)
- **Per-vault collections** – Each vault's NFT collection is independent
- **No supply cap** – Vaults can add more bars over time; invariant is *NFT count + untokenized count ≤ physical vault inventory*

The lack of a hard cap is intentional: vaults may acquire more gold over time. The invariant is *total tokenized + untokenized ≤ physical custody*, verified through periodic physical audits with re-encryption keys.

#### Burning (Redemption: NFT → Physical Custody)

Burning requires guardian approval **and** vault title transfer approval (via `TrustSPV`):

**Flow:**

1. **User owns NFT** (beneficial ownership)
2. **User requests redemption** (off-chain or via UI) – Specifies NFT tokenId, physical delivery address
3. **Compliance verified** (on-chain) – `GlobalGoldCompliance` and `VaultClientRegistry` confirm user still approved
4. **User submits title transfer request** (on-chain) – Records intent in `TrustSPV`
5. **Vault reviews request** (off-chain) – Verifies insurance, shipping, KYC/AML, outstanding fees
6. **Vault approves title transfer** (on-chain) – Vault operator submits approval to `TrustSPV`
   - **Critical**: This must happen before burn
7. **Guardian proposes burn** (on-chain) – Submits burn request:
   - Vault collection address
   - NFT tokenId
   - Reference to `TrustSPV` title transfer approval
8. **Guardian approval threshold met** (on-chain) – 3-of-5 guardians approve
9. **NFT burns automatically** (on-chain) – When threshold met:
   - NFT is destroyed
   - `VaultInventoryRecord` moves bar from Tier 1 (Tokenized) → Tier 2 (Redeemed)
   - `TrustSPV` marks title as transferred
   - No fees collected on burn (fees collected on tokenization)
10. **Vault delivers physical gold** (off-chain) – Ships bar or arranges pickup

**Authorization checks:**

```
// Pseudocode
function submitBurnRequest(
    address vaultCollection,
    uint256 tokenId
) external onlyOwner {
    require(!paused, "Contract paused");
    require(GlobalGoldGoldBar(vaultCollection).ownerOf(tokenId) != address(0), "NFT doesn't exist");
    require(TrustSPV.isTitleApproved(tokenId), "Title transfer not approved by vault");
    require(VaultInventoryRecord.getTier(tokenId) == 1, "Not tokenized");
    
    // Submit for guardian approval
    _submitAction(BURN_ACTION, [vaultCollection, tokenId], []);
}

// Executed when threshold met
function _executeBurn(address vaultCollection, uint256 tokenId) internal {
    // Burn NFT
    GlobalGoldGoldBar(vaultCollection).burn(tokenId);
    
    // Update inventory tier
    VaultInventoryRecord.updateTier(tokenId, 1, 2); // Tier 1 → Tier 2 (Redeemed)
    
    // Mark title as transferred in TrustSPV
    TrustSPV.finalizeTransfer(tokenId);
    
    emit Redemption(vaultCollection, tokenId);
}
```

**Key properties:**

- **Title transfer approval required** – `TrustSPV` must have vault approval before burn can be proposed
- **User does not burn directly** – Guardian proposes, approves, executes (prevents accidental loss)
- **Burn requires M-of-N guardian approvals** (3-of-5)
- **Burn happens before physical delivery** – Prevents user from retaining NFT after receiving gold (double-spend)
- **Inventory tracking** – Tier 1 → Tier 2 transition recorded on-chain
- **No fees on burn** – Fees collected during tokenization, not redemption

**Critical Sequence**:
- Vault title transfer approval (Step 6) **must** precede guardian burn approval (Step 8)
- If vault refuses title transfer, NFT remains (user keeps beneficial ownership but no physical custody)
- If burn happens before delivery, user has legal recourse under custody agreements (NFT already destroyed)

**Why This Complexity**:
- Prevents double-spend (claiming physical gold while retaining NFT)
- Prevents vault theft (burning NFT without custody handover)
- Creates on-chain audit trail of both ownership layers (beneficial + title)
- Separates instant on-chain ownership from regulated off-chain custody transfer

#### Pausing

Pausing requires guardian approval, with potential for emergency execution:

**Flow:**

1. Owner submits pause request
2. Guardian addresses approve (may use higher threshold for emergency actions)
3. When threshold is met, contract pauses automatically
4. All transfers are blocked until unpause is approved

**Emergency scenarios:**

The Guardian system supports **out-of-order execution** for critical actions like pausing. This means a pause request can execute immediately when threshold is met, even if other requests are pending in the queue.

```
// Pseudocode
function submitPauseRequest() external onlyOwner {
    require(!paused, "Already paused");
    _submitAction(PAUSE_ACTION, [], [], []);
}

// May execute out-of-order for emergencies
function _executePause() internal {
    paused = true;
    emit Paused();
}
```

**Use cases:**

- Smart contract exploits discovered but not yet patched
- Regulatory orders to halt operations
- Custodian insolvency (prevent transfers while resolving claims)

**Limitation:** Pausing does not freeze balances—it only prevents transfers. Users can still query balances and approval state. Unpause requires a separate guardian-approved action.

### Whitelist Registry

The whitelist is a separate contract to enable independent updates without upgrading the token contract.

#### State Variables

- `whitelisted` – Mapping of address to boolean
- `manager` – Address authorized to update the whitelist (typically the Guardian or a dedicated compliance role)

#### Core Functions

```
function addToWhitelist(address user) external onlyManager {
    whitelisted[user] = true;
    emit AddedToWhitelist(user);
}

function removeFromWhitelist(address user) external onlyManager {
    whitelisted[user] = false;
    emit RemovedFromWhitelist(user);
}

function isWhitelisted(address user) external view returns (bool) {
    return whitelisted[user];
}
```

**Key properties:**

- Whitelist changes are permissioned (only manager can update)
- Changes are immediate (no time-lock)
- Removal does not burn user balances (just prevents transfers)

If a user is removed from the whitelist, they cannot send or receive tokens, but they retain ownership. This allows for temporary suspensions (e.g., pending additional KYC) without destructive actions.

#### Batch Operations

For gas efficiency, the registry supports batch updates:

```
function addBatch(address[] calldata users) external onlyManager {
    for (uint256 i = 0; i < users.length; i++) {
        whitelisted[users[i]] = true;
        emit AddedToWhitelist(users[i]);
    }
}
```

This is critical for onboarding large cohorts (e.g., users from a partner platform).

### Guardian Authorization System

The token contract inherits from a Guardian base contract, which provides built-in multi-signature approval logic. This is not an external multisig—it's part of the contract itself.

**Architecture:**

```
Token Contract (inherits from Guardian)
└── Guardian approval logic (built-in)
    ├── Multiple guardian addresses (3-5 authorized signers)
    ├── Approval threshold (e.g., 3-of-5 required)
    ├── Action submission and approval tracking
    └── Sequential execution with out-of-order cancellation
```

**Typical configuration:**

- **3-of-5 approval threshold** – Three guardian approvals required from five authorized addresses
- **Geographic distribution** – Guardian addresses controlled by signers in different jurisdictions
- **Organizational distribution** – Mix of internal team, custodian representative, legal counsel
- **On-chain approval state** – All approvals, disapprovals, and pending actions are stored in the contract

**How it works:**

1. Owner submits an action request (e.g., mint 100 tokens to address X)
2. Request is recorded on-chain with a unique ID
3. Guardian addresses can approve or disapprove the request
4. When approval threshold is met (e.g., 3 approvals), action executes automatically
5. When disapproval threshold is met, request is cancelled immediately
6. All approval/disapproval activity is recorded in contract events

## Invariants

The system enforces several critical invariants across 12+ contracts:

### 1. Tokenized + Untokenized ≤ Physical Custody (Per-Vault)

The Guardian and vault operators are responsible for ensuring:

```
Per-vault: (Tier 0 Untokenized + Tier 1 Tokenized) ≤ Physical gold in vault
Protocol-wide: SUM(all vaults) ≤ Total physical custody
```

This cannot be fully enforced on-chain because contracts have no oracle for physical custody. Instead:

- **Untokenized inventory** – Vault adds encrypted records (Tier 0) after physical acquisition
- **Tokenization** – Guardian only approves minting after vault confirms allocation
- **Periodic audits** – Off-chain reconciliation compares on-chain inventory (decrypted Tier 0 + Tier 1 NFTs) to physical vault audits
- **Discrepancies** – Trigger Guardian review and potential vault suspension
- **Tier 2 (Redeemed)** – Excluded from inventory count (already delivered)

**Per-Vault Tracking**:
- Each vault's `VaultInventoryRecord` tracks Tier 0, Tier 1, Tier 2 separately
- Auditors need re-encryption keys to decrypt Tier 0 for full reconciliation
- NFT count (Tier 1) is publicly auditable

### 2. Title Transfer Requires Vault Approval

The system enforces:

```
NFT burn ⇒ TrustSPV.isTitleApproved(tokenId) == true
```

**On-chain enforcement**:
- `submitBurnRequest()` reverts if `TrustSPV` does not have vault approval for the tokenId
- Guardian cannot approve burn without prior vault title transfer approval
- Prevents NFT burn without custody handover (protects user)
- Prevents physical delivery without NFT burn (protects vault from double-spend)

**Off-chain coordination**:
- Vault must approve title transfer before Guardian approves burn
- User trusts vault to honor approved title transfers (custody agreements, legal recourse)
- Vault trusts Guardian to not approve fraudulent tokenization

### 3. Inventory Tier Transitions Are Sequential

The system enforces:

```
Tier 0 (Untokenized) → Tier 1 (Tokenized) → Tier 2 (Redeemed)
```

**On-chain checks**:
- Tokenization requires `inventoryRecordId` is Tier 0
- Burn requires `tokenId` is Tier 1
- Tier 2 assets cannot be retokenized (prevents double-spend)

**VaultInventoryRecord validation**:
- `updateTier()` function validates previous tier before transition
- Events emitted for all tier transitions (audit trail)

### 4. Only Whitelisted Addresses Hold NFTs

The contract enforces:

```
For all addresses with balance > 0, whitelisted[address] == true
```

This is enforced at transfer time. If a user is removed from the whitelist, they cannot transfer out, but their balance remains. This prevents the invariant from being broken by whitelist removals.

A future enhancement could allow the Guardian to force-transfer tokens from de-whitelisted addresses to a recovery contract, but this was deferred due to legal complexity.

### 3. Paused State Prevents Transfers

When `paused == true`, all transfers revert. This is enforced in the `_transfer` function.

**Limitation:** Pausing does not prevent `approve` calls (ERC-20 allowances). A malicious user could approve a third party during a pause, then execute the transfer after unpause. This is acceptable because the pause is for emergencies, not long-term restrictions.

### 4. No Arbitrary Minting

Minting requires M-of-N guardian approvals enforced by the inherited Guardian contract. This makes unauthorized minting require collusion of M guardian address controllers.

**Threat model:** If M guardian controllers collude, they can approve mints of unbacked tokens. This is mitigated by:

- Guardian address selection (trusted individuals, geographically distributed)
- Monitoring for unexpected mints (alerts if supply increases without custodian confirmation)
- On-chain approval transparency (all approvals are recorded and auditable)
- Legal accountability (guardian address controllers are known entities)

## Authorization Model Details

### Role Hierarchy

1. **Owner** – Can submit action requests (mint, burn, pause, upgrade)
2. **Guardian Addresses** (3-5 addresses with M-of-N approval requirement) – Approve or disapprove action requests
3. **Whitelist Manager** (could be owner or delegated) – Add/remove addresses from whitelist
4. **Users** (whitelisted) – Transfer tokens
5. **Everyone** (permissionless) – Read contract state

The guardian approval system is the root of trust. If M guardian address controllers collude, they can approve any action. This is why guardian selection, geographic distribution, and organizational separation are critical.

### Guardian Management

Guardian addresses can be added or removed through guardian-approved actions:

**Add Guardian:**

```
// Pseudocode
function submitAddGuardianRequest(address newGuardian) external onlyOwner {
    require(newGuardian != address(0), "Invalid address");
    require(newGuardian != owner(), "Owner cannot be guardian");
    _submitAction(ADD_GUARDIAN_ACTION, [], [newGuardian], []);
}
```

**Remove Guardian:**

```
function submitRemoveGuardianRequest(address guardian) external onlyOwner {
    require(isGuardian(guardian), "Not a guardian");
    _submitAction(REMOVE_GUARDIAN_ACTION, [], [guardian], []);
}
```

**Key properties:**

- Adding/removing guardians requires approval from existing guardians
- Owner cannot be a guardian (prevents single point of failure)
- Guardian count and threshold can be adjusted dynamically
- All guardian changes are recorded on-chain

This enables:

- Rotating guardian addresses (key rotation, personnel changes)
- Adjusting approval thresholds as the system scales
- Migrating to DAO governance structure (future)
- Responding to compromised guardian addresses

## Correctness Enforcement

The contracts enforce correctness through:

### 1. Require Statements

All state-changing functions use `require` to validate preconditions. If any check fails, the entire transaction reverts and no state changes.

### 2. Reentrancy Guards

External calls (if any, e.g., interacting with the whitelist registry) are protected by reentrancy guards to prevent reentrancy attacks.

### 3. Safe Math

All arithmetic uses overflow/underflow protection (Solidity 0.8+ default behavior or SafeMath library).

### 4. Event Logging

Every state change emits an event. These events are indexed off-chain for:

- Monitoring (detect anomalies)
- Auditing (generate compliance reports)
- Reconciliation (compare on-chain state to custodian records)

Events are immutable and part of the blockchain's permanent history.

### 5. No Logic in UI

The UI does not enforce any business logic. It only constructs transactions. All authorization and validation happens on-chain.

**Why this matters:** A compromised or malicious UI cannot bypass contract rules. Users can interact directly with the contracts using Etherscan or other tools.

## Upgrade Mechanism

Contracts use the transparent proxy pattern:

- **Proxy** – Holds state, forwards calls to implementation
- **Implementation** – Contains logic, can be swapped
- **Admin** – Can change the implementation address (held by Guardian)

### Upgrade Process

1. Guardian proposes new implementation by calling `upgradeTo(newAddress)`
2. Time-lock (48 hours) begins
3. Off-chain notification: email, Discord, public post
4. Stakeholders review new implementation code (public, verified on Polygonscan)
5. If objections arise, Guardian can cancel upgrade
6. After time-lock expires, upgrade executes automatically or Guardian finalizes

### State Migration

Upgrades do not migrate state—state remains in the proxy. The new implementation must be compatible with the existing storage layout.

**Risk:** If the storage layout changes incompatibly, the contract could corrupt state. This is mitigated by:

- Storage layout reviews during audits
- Testing upgrades on testnet with identical state
- Using storage gaps (reserved slots) to allow future additions

## Edge Cases and Failure Modes

### User Removed from Whitelist

If a user is removed while holding tokens:

- They cannot send tokens
- They cannot receive tokens
- Their balance remains (no forced burn)

**Resolution:** User must resolve compliance issue (re-KYC) to regain whitelist status. Alternatively, Guardian can force-transfer tokens to a recovery contract (future feature).

### Guardian Addresses Lost

If M or more guardian addresses lose their private keys:

- No more approvals can reach threshold
- No minting, burning, pausing, or upgrades
- Tokens can still transfer among whitelisted users (existing functionality continues)
- Pending requests remain in queue but cannot execute

**Resolution:** If fewer than M addresses are lost, remaining guardians can approve adding new guardians to replace lost ones. If M or more addresses are lost, the system enters an extinction scenario with no governance capability. This is why guardian key management (hardware wallets, geographic distribution, documented recovery procedures) is critical.

### Custodian Insolvency

If the custodian goes bankrupt:

- Tokens remain transferable on-chain
- No new mints (Guardian cannot confirm metal allocation)
- Redemptions fail (no physical gold to deliver)
- Tokens become claims on bankruptcy estate

**Resolution:** Legal process. Contracts cannot fix this.

### Polygon Reorg Before Checkpoint

If a mint transaction is included in a block that reorgs:

- The mint may disappear
- Off-chain systems should not treat the mint as final until checkpointed
- The Guardian should wait for checkpoint before notifying the user

**Resolution:** Operational discipline—critical transactions wait for checkpoint finality.

## Design Tradeoffs

### Centralization vs. Responsiveness

By giving the Guardian broad powers, the system can respond quickly to emergencies. But this centralizes risk.

**Chosen tradeoff:** Centralized Guardian, but with multisig and transparency. This prioritizes regulatory compliance and user safety over decentralization purity.

### On-Chain vs. Off-Chain

Whitelist state is on-chain, but KYC data is off-chain. This keeps sensitive user data private while making authorization transparent.

**Chosen tradeoff:** On-chain whitelist, off-chain compliance database. This balances privacy with auditability.

### Hard Cap vs. Dynamic Supply

No hard cap on total supply, relying on off-chain coordination to enforce supply ≤ custodied gold.

**Chosen tradeoff:** Dynamic supply. This allows the system to scale as more gold is added to custody, without requiring contract upgrades.

## Lessons from Design

1. **Simplicity over features** – Early versions had complex escrow and conditional transfer logic. Stripped down to bare ERC-20 with permissions. Easier to audit, less attack surface.

2. **Events are critical** – Without comprehensive event logging, off-chain reconciliation would be impossible. Events were added retroactively after initial deployment—should have been first-class from the start.

3. **Time-lock conflicts** – Wanted time-locks on upgrades (security) but also wanted fast response to bugs (operational). Chose short time-lock (48h) as compromise. In retrospect, should have had separate emergency upgrade path with higher multisig threshold.

4. **Whitelist churn** – Did not anticipate frequency of whitelist changes (users re-KYC, addresses change, sanctions updates). Gas costs for individual updates were acceptable, but batch operations should have been included from day one.

5. **No on-chain oracle** – Deliberately avoided oracles for gold price or custody data. This kept the contracts simple and reduced attack surface. But it means the system cannot enforce supply invariants on-chain. Acceptable tradeoff.
