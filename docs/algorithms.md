# Algorithms

[Docs hub](README.md) | [Getting started](getting-started.md) | [Bridge and benchmarking notes](bridge-and-benchmarks.md)

## Signature Algorithms

The crate currently models these signature algorithms in
[`SignatureAlgorithm`](../src/lib.rs):

- `Dilithium3`
- `Dilithium5`
- `Falcon1024`
- `SphincsSha256128s`

## Key Exchange

The crate currently models:

- `Kyber1024`

via [`KeyExchangeAlgorithm`](../src/lib.rs).

## Current Module Map

- [`src/lib.rs`](../src/lib.rs) - core algorithms, keypairs, signing, verify,
  key persistence, and KEM support
- [`src/bridge.rs`](../src/bridge.rs) - bridge payload formats, replay
  protection, chain-specific hashing, and multi-signature validation
- [`src/performance.rs`](../src/performance.rs) - benchmark and gas-estimation
  helpers

## Supporting Primitives

The crate also uses:

- BLAKE3
- SHA-2
- SHA-3 / Keccak
- AES-GCM
- PBKDF2

These are used for hashing, payload normalization, and key-storage helpers.
