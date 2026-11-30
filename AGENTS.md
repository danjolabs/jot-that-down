# jot-that-down

A schema-first workspace engine: a flat folder of `<id>.md` notes whose frontmatter is typed by a
standard JSON Schema (`schema.json`), configured by `workspace.toml`, with a rebuildable SQLite
index. Rust core (`jot-core`) and one surface, the `jot` CLI.

## Read first

- `README.md` — what jot does, the decisions behind it, and the dependency choices
- `crates/jot-core/README.md` and `crates/jot-cli/README.md` — each crate's scope

## Gate

```sh
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

To put the current build on your PATH:

```sh
cargo install --path crates/jot-cli --locked
```

## Rules

- The design decisions in `README.md` are deliberate. Found a good reason to revisit one? Stop and
  ask.
- Surfaces never touch the filesystem or SQLite. Everything goes through `jot-core`.
- `jot-core` is used as a git dependency by other projects. Call out every change to its public API.
- Markdown files are the source of truth. The index is derived and disposable.
- jot never writes a note that fails `schema.json`. Every write goes through core's one validator.
- No cascading delete, no foreign keys.
- Changing or deleting an existing test assertion is called out in the report, never done quietly
  to get to green.
- Use the LSP tools when they're available, in preference to grep, for anything the language server
  answers better: finding references before a rename, locating a definition, checking a type.

  **The first LSP call in a session is not trustworthy.** Until rust-analyzer finishes indexing,
  `findReferences` answers *"No references found"*, which reads exactly like a true zero. Warm the
  server with a `hover` on a documented symbol; when the doc comment comes back, references can be
  believed.

  **`cargo` is the arbiter, not the language server.** rust-analyzer's diagnostics go stale during a
  wide refactor. Never conclude the tree is broken — or clean — from LSP diagnostics alone; the gate
  decides.
