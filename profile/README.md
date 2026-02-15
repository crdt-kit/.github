# crdt-kit

**Conflict-Free Replicated Data Types for edge computing and local-first applications.**

Build offline-capable, collaborative apps that sync seamlessly. Define your schema once, generate a complete persistence layer with repositories, migrations, event sourcing, and delta sync.

### Crates

| Crate | Description |
|-------|-------------|
| [`crdt-kit`](https://crates.io/crates/crdt-kit) | Core CRDT types: GCounter, PNCounter, LWWRegister, MVRegister, GSet, TwoPSet, ORSet, Rga, TextCrdt |
| [`crdt-store`](https://crates.io/crates/crdt-store) | Persistence backends: SQLite, redb, in-memory |
| [`crdt-migrate`](https://crates.io/crates/crdt-migrate) | Versioned serialization with automatic schema migrations |
| [`crdt-codegen`](https://crates.io/crates/crdt-codegen) | Code generation from TOML schemas |
| [`crdt-cli`](https://crates.io/crates/crdt-cli) | CLI tool: `crdt generate`, `crdt dev-ui`, `crdt inspect` |
| [`crdt-dev-ui`](https://crates.io/crates/crdt-dev-ui) | Embedded web panel for database inspection |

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
assert_eq!(counter_a.value(), 3);
```

### Links

- [Documentation](https://docs.rs/crdt-kit)
- [Repository](https://github.com/crdt-kit/crdt-kit)
- [Changelog](https://github.com/crdt-kit/crdt-kit/blob/master/CHANGELOG.md)
- [Development Guide](https://github.com/crdt-kit/crdt-kit/blob/master/DEVELOPMENT.md)
