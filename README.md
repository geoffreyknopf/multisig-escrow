# Overview

The goal of this project is to create a framework for multi-party cryptographic signatures of contracts facilitated by an escrow service.

A centralized escrow service is intentionally used so this can be adopted without an underlying blockchain. The goal is to allow a blockchain to be optionally included to improve resiliance, non-repudiation, and accountability.

Phases:
1. Design cryptographic signature scheme and publish Rust crate for this.
2. Define a protocol for executing the signature scheme via an escrow service.
3. Implement the protocol via an escrow service.
4. Secure the escrow service with an authentication/authorization scheme.
5. Define the requirements for integrating 3rd parties with the escrow protocol.
6. Integrate the escrow service with multiple 3rd party APIs to demontrate it on a real contract.
7. Provide optional integration with a blockchain for storage.