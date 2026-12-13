---
name: adr
description: Author or promote an architecture decision record in docs/decisions/ for API, crate-boundary, or concurrency changes in tf_tree.
---

# Decision Record Workflow (`tf_tree`)

1. Read [`docs/decisions/README.md`](../../../docs/decisions/README.md) and existing records before introducing a new public API, crate boundary, unsafe kind, or concurrency protocol change.
2. Start unapproved design changes as a `draft` record using the next sequential number in `docs/decisions/` (never land speculative design changes directly in code or cite a `draft` record as settled).
3. Include clear acceptance criteria and a per-PR implementation plan when marking a record `ready`.
4. Never cite `path.rs:LINE` locations in prose or comments (use symbol names).
5. Stage the new record with explicit `git add <path>` (never `git add -A`) and verify Markdown tables, links, and citation invariants with `just artifact-versions` and `just lint`.
