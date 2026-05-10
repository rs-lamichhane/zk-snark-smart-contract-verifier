# ZK-SNARK Smart Contract Compliance Verifier

This repository contains the Solidity smart contract architecture developed for my MSc dissertation: *"A Privacy-Preserving, Zero-Trust Smart Contract Compliance Auditing SaaS using Zero-Knowledge Proofs and DLT."*

## Project Context
Current blockchain compliance systems require users to post plaintext data on-chain, violating GDPR and data privacy laws. This project solves that by utilizing **zk-SNARKs (Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge)**. 

Using this system, a user can generate a cryptographic proof off-chain that they satisfy a specific compliance policy, and the Smart Contract can verify that proof mathematically without ever seeing the user's private data.

## Architecture
1. **Off-Chain Prover (Circom/snarkjs):** Compiles a mathematical circuit of the compliance policy and generates a `proof.json`.
2. **On-Chain Verifier (Solidity):** The `Verifier.sol` contract uses Elliptic Curve Pairing precompiles to verify the Groth16 proof in constant time (O(1)), regardless of the complexity of the compliance policy.

## Usage
*This repository contains the architectural mock. Full source code is withheld to comply with university academic integrity policies.*
