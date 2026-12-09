# Contributing

The repository is in M0: the design is written, there is no code yet. Read the
[design](docs/design.md), the [roadmap](docs/roadmap.md) and the [decision log](DECISIONS.md)
before changing anything. A change of direction is a new entry in `DECISIONS.md`, not a silent edit.

## Rules

1. **Public APIs of the pragma components only.** No private hooks, no forks. This plugin works in a
   pair with Continuum and the other components (design, "Working with the pragma components").
   If a component lacks something, ask that component. For physics, open an issue in
   [Continuum](https://github.com/razedproduction/pragma.component-physics) asking for a generic
   service (its `docs/plugin-services.md` §1). Do not work around the gap here.
2. **No physics solvers here.** Solvers live only in Continuum (Continuum DECISIONS #53). This plugin
   computes forces and targets for its own items inside its in-step stage.
3. **Determinism (tier A).** Do not iterate over hash maps in the stage, and do not split work by
   worker count. Randomness comes only from Continuum's seeded per-extension generator (PS-16).
4. **No panics.** No `unwrap`/`expect`/`panic!`/unchecked indexing in library code; failures are
   typed errors or reported recoveries.
5. **Fault tolerance has a test.** Every fallback (`on_fault`) is covered by a fault-injection test.
6. **Speed-ups come with a benchmark**, with golden hashes unchanged.

## Before a PR

From the M0 skeleton on, as in pragma.core and Continuum:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
cargo deny check
```

## Language

Everything in the repository is written in English.
