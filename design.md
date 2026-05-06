# Overview

Multi-party cryptographic signatures of contracts.

# Why An Escrow Service Is Needed

Coordinating multi-party signatures on contracts is complex. Existing solutions involve running consensus protocols on blockchains to establish agreement on state. The downside of this approach is that it requires web3 adoption which many products are not willing to do since integration is complex.

A trusted 3rd party escrow service solves this problem more simply by coordinating signature collection and certification into one place, so a single party can atomically approve/reject the transaction. The 3rd party is assumed to have no interest in the outcome of the transactions and therefore has no interest in tampering with the contract, forging signatures, or denying service by rejecting valid contracts.

# Signature Flow

Contract Proposal -> Signature Collection -> Escrow Certification -> Atomic Transaction

1. User sends initial contract proposal signed with their private key to the escrow service.
2. Escrow service collects contract signatures from all relevant 3rd parties.
3. Escrow service validates all party signatures and certifies the contract with its own signature.
4. Escrow service stores the certified contract for record keeping purposes.
5. Escrow notifies all parties that the contract has been certified.

Requirements:
- The proposal must include a contract expiration date/time. This allows all parties to agree within a limited time window and prevents a single party from delaying contract execution to an indefinite time in the future.
- All relevant parties must independently agree to the contract before signing. All relevant parties should confirm that they accept the expiration time. A long expiration exposes parties to greater risk since they cannot revoke a signature on a pending contract.
- A contract should be rejected if the escrow service does not recognize any of the public keys included on the contract. This implies that a party on the contract is not registered with the escrow service.
- A contract should be rejected if a party is mentioned in the contract that is not part of the required signature list.
- A contract should be rejected by the escrow service if any of the signatures cannot be validated according to the party's public key.
- A contract should be rejected by the escrow service if any party refuses to provide a signature.
- A contract should be rejected by the escrow service if the contract has expired before the service has completed certification of the contract.
- The escrow service should only sign the contract after it has collected and validated all relevant party signatures.
- The escrow contract signature must cover the entire contract and all party signatures so signatures cannot be modified after certification.
- The escrow service must notify all relevant parties once it has certified the contract.

The escrow service is impartial to the contents of the contract. It is only concerned with validating the structure and signature scheme indicating that all relevant parties have agreed to the same contract. The escrow service is required to certify the contract and notify all parties so the contract/transaction can be executed atomically with non-repudiation.

## Contract Proposal Phase

### User Flow

From the perspective of the user/proposer, all they see is their interaction with the escrow service.
They send the escrow service the initial contract proposal then wait to be notified regarding whether the contract was certified or rejected.

### Contract Requirements

- The contract must be signed by the user making the initial proposal.
- The contract should list public keys of all parties a signature is required from.
- The contract should refer to parties by their public key so any legally binding statements can be tied to the party's cryptographic identity. Shorthand can refer to the index of the public key in the required signature list rather than the entire public key.
- The contract must be encrypted in transit between the escrow service and all relevant parties. This enforces confidentiality of contracts which may be sensitive.

### Contract Proposal Struct

```rust
/// 16-byte unique identifier; provides replay protection.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct ContractId(#[serde(with = "serde_bytes")] pub [u8; 16]);

/// Unix epoch seconds.
pub type Timestamp = i64;

/// The document being agreed to. Canonical bytes are deterministic CBOR of this struct.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct Contract {
    pub id: ContractId,
    pub version: u32,
    pub expiration: Timestamp,
    /// Required signers in fixed order. A signer's position in this list is their identifier.
    pub required_signers: Vec<PublicKey>,
    /// Opaque payload; escrow does not interpret contract content.
    #[serde(with = "serde_bytes")]
    pub content: Vec<u8>,
}
```

## Signature Collection Phase

### Signed Contract Struct

```rust
/// Contract with set of party signatures, awaiting escrow certification.
/// `party_signatures` is sorted ascending by `signer_index` so canonical bytes are unambiguous.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct SignedContract {
    pub contract: Contract,
    pub party_signatures: Vec<PartySignature>,
}
```

### Certified Contract Struct

```rust
/// Final certified contract. `escrow_signature` is ECDSA over `SHA-256(canonical bytes of signed)`.
/// The escrow service's public key is known to all parties out of band.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct CertifiedContract {
    pub signed: SignedContract,
    pub escrow_signature: Signature,
}
```

# Escrow Service Requirements

- All parties must authenticate with the escrow service prior to interacting with it.
- The escrow service only allows signers listed in the initial proposal to sign the contract.
- The escrow must store all certified contracts in a database so they can be referenced in case of a dispute to enforce non-repudiation.

# Signature Requirements

ECDSA signatures have been selected due to favorable performance and key size.
The secp256k1 curve has been selected for compatibility with Bitcoin/Ethereum blockchains to align with future blockchain integration.
3rd party signatures should be over the SHA-256 hash of the contract.
The escrow certification signature should be over the SHA-256 hash of the contract and all 3rd party signatures.

Before signing, the contract bytes and relevant signatures must be deterministically serialized before hashing then signing the hash.
This ensures that signatures are deterministic and verifiable for known input. Non-deterministic ordering of bytes could result in different valid signatures for the same set of bytes.

`ciborium` serialization is selected since it is deterministic and portable to different languages (well-defined format and good library support in many languages). Future blockchain integrations may require porting this implementation to other languages.

```rust
/// SEC1-compressed secp256k1 public key (33 bytes).
/// Encoding is a demo default; revisit when public-key registration is designed.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct PublicKey(#[serde(with = "serde_bytes")] pub [u8; 33]);

/// Raw ECDSA secp256k1 signature: `r || s` (64 bytes).
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct Signature(#[serde(with = "serde_bytes")] pub [u8; 64]);

/// A single party's signature, identified by index into `Contract::required_signers`.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
pub struct PartySignature {
    pub signer_index: u32,
    pub signature: Signature,
}
```

# Open Questions

- How will inline references to public keys in the contract body be formatted?
- Should the notification API be async? Or should parties poll via REST?
- How will parties authenticate to the escrow service? E.g. TLS, tokens?
- How will the escrow service authenticate to other party APIs? E.g. TLS, tokens?
- How will the escrow service register public keys from parties in advance? How will key rotations work? What format to use for public keys? E.g. SEC1 compression.