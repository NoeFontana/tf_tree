---
name: release
description: Prepare and verify a tf_tree release across Cargo crates, Python wheels, CLI archives, changelog, and signed tags.
---

# Release Workflow (`tf_tree`)

1. Synchronize version metadata across the workspace and excluded crates (`Cargo.toml`, `crates/tf_tree_py/Cargo.toml`, `pyproject.toml`, `CHANGELOG.md`), keeping publishable crate order intact (`tf_tree_math`, `tf_tree_arena`, `tf_tree_ipc`, `tf_tree_core`, `tf_tree`). Check [`CONTRIBUTING.md`](../../../CONTRIBUTING.md) and [`Cargo.toml`](../../../Cargo.toml).
2. Ensure [`CHANGELOG.md`](../../../CHANGELOG.md) has a dated `## [<version>]` section (not marked unreleased) and [`AGENTS.md`](../../../AGENTS.md) MSRV matches `[workspace.package] rust-version`.
3. Run full local verification before tagging:
   - `just artifact-versions`
   - `just msrv`
   - `just lint`
   - `just audit`
   - `just stable-tier-check`
   - `just doc`
   - `just book`
   - `just test`
   - `just py-lint` and `just py-test`
4. Verify workflow dry-runs cleanly (`.github/workflows/release.yml` and `.github/workflows/wheels.yml`), create an annotated/signed `v<version>` tag only with explicit release authorization, and push the tag to publish.
