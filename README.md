# Dytallix PQC

Post-quantum cryptography primitives and CLI tools for Dytallix.

This repository contains the standalone Rust cryptography crate extracted from
the Dytallix node workspace so the cryptographic implementation can be reviewed,
tested, and versioned independently.

## Quick Links

- [Docs hub](docs/README.md)
- [Getting started](docs/getting-started.md)
- [Algorithms](docs/algorithms.md)
- [CLI reference](docs/cli-reference.md)
- [Bridge and benchmarking notes](docs/bridge-and-benchmarks.md)
- [FAQ](docs/faq.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Changelog](CHANGELOG.md)
- [License](LICENSE)

## What This Repository Contains

- [`src/lib.rs`](src/lib.rs) - key generation, signing, verification, KEM support,
  key persistence, and error types
- [`src/bridge.rs`](src/bridge.rs) - bridge-specific signing, payload handling,
  replay protection, and multi-signature validation
- [`src/performance.rs`](src/performance.rs) - PQC performance and gas-cost benchmarking
- [`src/bin/`](src/bin) - CLI helpers for key generation, raw key export,
  signing, verification, and PQC evidence generation

## Supported Primitives

Public-facing documentation in this repo uses the current NIST FIPS-era names.
The internal Rust enums still use legacy upstream identifiers for compatibility.

### Signatures

- ML-DSA-65 (`Dilithium3` lineage)
- ML-DSA-87 (`Dilithium5` lineage)
- FN-DSA-1024 (`Falcon1024` lineage)
- SLH-DSA-SHA2-128s (`SPHINCS+ SHA2-128s-simple` lineage)

### Key Exchange

- ML-KEM-1024 (`Kyber1024` lineage)

### Supporting Cryptography

- BLAKE3
- SHA-2
- SHA-3 / Keccak
- AES-GCM
- PBKDF2

See [Algorithms](docs/algorithms.md) for the implementation map and the
legacy-to-FIPS naming table.

## Prerequisites

Install [Rust](https://www.rust-lang.org/tools/install) with `rustup`. That
provides the Rust toolchain and `cargo` required to build the crate and run the
CLI tools in this repository.

## Build

```bash
cargo build --release
```

Run tests:

```bash
cargo test
```

## CLI Tools

The crate includes several helper binaries:

- `keygen`
- `keygen_raw`
- `sign`
- `verify`
- `pqc_evidence`

See [CLI reference](docs/cli-reference.md) for commands and file outputs.

## Why This Exists

Dytallix uses post-quantum primitives throughout the stack. Publishing the PQC
crate separately makes it easier to:

- audit the cryptographic implementation in isolation
- validate supported algorithms and key formats
- run standalone evidence generation and interoperability checks
- evolve cryptographic code without coupling every change to the full node repo

## Related Repositories

- [dytallix-sdk](https://github.com/DytallixHQ/dytallix-sdk)
- [dytallix-node](https://github.com/DytallixHQ/dytallix-node)
- [DytallixHQ](https://github.com/DytallixHQ)
