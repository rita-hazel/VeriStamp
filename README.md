# VeriStamp 📜🔐

**Immutable Document Verification Layer on Bitcoin via Stacks**

---

## Overview

**VeriStamp** is a smart contract built on the [Stacks blockchain](https://www.stacks.co/) that transforms Bitcoin’s security into a **decentralized notary service**. By embedding document fingerprints (SHA-256 hashes) into the Stacks blockchain, it provides **tamper-proof proof-of-existence** and authenticity—without revealing document contents.

Ideal for:

* Intellectual property timestamping
* Legal and contractual verification
* Compliance logging
* Proof-of-possession use cases

---

## Features

* ✅ **Document Attestation**: Register SHA-256 hashes as attestations, locked to a recipient.
* 🔍 **Hash Verification**: Verify that a provided hash matches the registered content.
* 🧑‍💼 **User Statistics**: Track attestations per user.
* 📈 **Verification Analytics**: Count how many times a hash has been validated.
* 🔒 **Immutable Record Keeping**: Ensures auditable and permanent logging on-chain.
* ⚙️ **Protocol Version Control**: Upgrade mechanism restricted to contract owner.

---

## System Architecture

### Contract Name

`veristamp.clar`

### Actors

* **Issuer**: The principal (user) who creates the attestation.
* **Subject**: The recipient or intended validator of the attestation.
* **Verifier**: Any user providing a hash to validate against the record.

### Data Model

#### 1. `attestations` (map)

Stores the attestation record:

```clarity
{
  issuer: principal,
  subject: principal,
  content-hash: (buff 32),
  created-at: uint,
  block-height: uint,
  is-verified: bool
}
```

#### 2. `user-stats` (map)

Tracks number of attestations created per user:

```clarity
{ total-attestations: uint }
```

#### 3. `hash-index` (map)

Reverse index for fast hash lookup and verification count:

```clarity
{
  attestation-id: uint,
  verification-count: uint
}
```

#### 4. `attestation-counter` (var)

Global counter for unique attestation IDs.

#### 5. `protocol-version` (var)

Tracks current version of the contract.

---

## Public Functions

### 1. `create-attestation(subject, content-hash)`

Registers a new attestation.

* 🔒 Prevents self-attestation
* 📌 Anchors at current block height
* 🧾 Logs issuer, subject, and hash
* ⛓️ Hash is not exposed; only stored

### 2. `verify-attestation(attestation-id, provided-hash)`

Compares a provided hash to the registered one.

* ✅ If it matches, sets `is-verified` to `true`
* 🔄 Increments verification count
* ⚠️ Does not expose original content

### 3. `update-protocol-version(new-version)`

Admin-only function for version upgrade.

---

## Read-Only Functions

* `get-attestation(attestation-id)` → Full record by ID
* `get-user-stats(user)` → Attestation count by principal
* `get-total-attestations()` → Total created attestations
* `get-protocol-version()` → Current version number
* `hash-exists(hash)` → Check if hash is registered
* `get-verification-count(hash)` → Number of times a hash was verified

---

## Error Codes

| Code   | Description                            |
| ------ | -------------------------------------- |
| `u100` | Unauthorized (not contract owner)      |
| `u101` | Invalid attestation ID                 |
| `u102` | Attestation not found                  |
| `u103` | Invalid hash (must be 32 bytes)        |
| `u104` | Invalid principal (e.g., burn address) |
| `u105` | Invalid version (must be increasing)   |
| `u106` | Self-reference (issuer == subject)     |

---

## Contract Owner

The deploying address is assigned as `CONTRACT_OWNER` and can execute administrative tasks like version upgrades.

---

## Security Considerations

* **Immutability**: Once an attestation is created, it cannot be modified.
* **Privacy**: Only the document hash is stored; original content is never revealed.
* **Principal Validation**: Burn address is blacklisted; self-attestations are disallowed.
* **Data Consistency**: All verification attempts are tracked; original hashes remain untouched.

---

## Deployment Notes

* Ensure the deploying account is a trusted authority (as it becomes `CONTRACT_OWNER`).
* Versioning via `update-protocol-version` allows transparent protocol upgrades.
* SHA-256 hashing must be done off-chain before calling the contract.

---

## Future Enhancements (Optional)

* 🔏 Add optional metadata encryption
* 📑 Batch attestation registration
* 🧾 Off-chain storage pointers (e.g., IPFS/Ceramic links)
* 🧠 Integrate with decentralized identity (DID) standards

---

## License

MIT License — feel free to fork, audit, and contribute.

---

## Contact

Built for the Bitcoin-secured future of digital trust.
For feedback or collaboration: [Stacks Developer Discord](https://discord.gg/stacks)
