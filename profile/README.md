<div align="center">

<br>

<img src="https://raw.githubusercontent.com/crdt-kit/crdt-kit/master/assets/banner.png" alt="crdt-kit" width="600">

<br><br>

**Conflict-Free Replicated Data Types for Rust**

*Lightweight (~50KB), `no_std` compatible, optimized for IoT, edge computing, WASM, and local-first architectures.*

[![Crates.io](https://img.shields.io/crates/v/crdt-kit.svg?style=flat-square&logo=rust&color=e6522c)](https://crates.io/crates/crdt-kit)
[![Docs.rs](https://img.shields.io/docsrs/crdt-kit?style=flat-square&logo=docs.rs&color=1a6fe6)](https://docs.rs/crdt-kit)
[![License](https://img.shields.io/crates/l/crdt-kit.svg?style=flat-square&color=blue)](https://github.com/crdt-kit/crdt-kit/blob/master/LICENSE-MIT)

</div>

---

### Crates

| Crate | Version | Description |
|-------|---------|-------------|
| [`crdt-kit`](https://crates.io/crates/crdt-kit) | ![](https://img.shields.io/crates/v/crdt-kit?style=flat-square) | Core CRDT types: counters, registers, sets, sequences, collaborative text |
| [`crdt-store`](https://crates.io/crates/crdt-store) | ![](https://img.shields.io/crates/v/crdt-store?style=flat-square) | Persistence backends: SQLite, redb, in-memory |
| [`crdt-migrate`](https://crates.io/crates/crdt-migrate) | ![](https://img.shields.io/crates/v/crdt-migrate?style=flat-square) | Versioned serialization with automatic schema migrations |
| [`crdt-codegen`](https://crates.io/crates/crdt-codegen) | ![](https://img.shields.io/crates/v/crdt-codegen?style=flat-square) | Schema-driven code generation for persistence layers |
| [`crdt-cli`](https://crates.io/crates/crdt-cli) | ![](https://img.shields.io/crates/v/crdt-cli?style=flat-square) | CLI: `crdt generate`, `crdt dev-ui`, `crdt inspect` |
| [`crdt-dev-ui`](https://crates.io/crates/crdt-dev-ui) | ![](https://img.shields.io/crates/v/crdt-dev-ui?style=flat-square) | Embedded web panel for database inspection |

### Quick Start

```bash
cargo add crdt-kit --features serde
```

```rust
use crdt_kit::prelude::*;

let mut counter_a = GCounter::new("node-a");
let mut counter_b = GCounter::new("node-b");

counter_a.increment();
counter_b.increment();
counter_b.increment();

counter_a.merge(&counter_b);
assert_eq!(counter_a.value(), 3); // always converges
```

### Links

[Documentation](https://docs.rs/crdt-kit) · [Repository](https://github.com/crdt-kit/crdt-kit) · [Changelog](https://github.com/crdt-kit/crdt-kit/blob/master/CHANGELOG.md) · [Development Guide](https://github.com/crdt-kit/crdt-kit/blob/master/DEVELOPMENT.md)
