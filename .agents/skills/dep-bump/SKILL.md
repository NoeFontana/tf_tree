---
name: dep-bump
description: Update Rust or Python dependencies cleanly across root and excluded manifests in tf_tree and verify audit, MSRV, and lint gates.
---

# Dependency Bump Workflow (`tf_tree`)

1. Check [`AGENTS.md`](../../../AGENTS.md) dependency-budget rules (`tf_tree_core` and `tf_tree_math` core crates are `no_std` with strict dependency limits) and [`deny.toml`](../../../deny.toml).
2. Update lockfiles with `cargo update -p <crate>` (never hand-edit `Cargo.lock`, `crates/tf_tree_py/Cargo.lock`, or `uv.lock`), remembering that `crates/tf_tree_py` is excluded from the root Cargo workspace and needs `--manifest-path crates/tf_tree_py/Cargo.toml`.
3. Re-verify all dependency, MSRV, and packaging gates:
   - `just audit`
   - `cargo deny --manifest-path crates/tf_tree_py/Cargo.toml --config deny.toml check`
   - `just msrv`
   - `just lint`
   - `just test`
4. Include `[no changelog]` in commit messages for non-release-visible dependency maintenance commits when required by `just artifact-versions`.
