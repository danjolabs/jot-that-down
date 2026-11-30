# jot-that-down

A schema-first workspace engine: a flat folder of `<id>.md` notes whose frontmatter is typed by a
standard JSON Schema (`schema.json`), configured by `workspace.toml`, with a rebuildable SQLite
index. Rust core (`jot-core`) and one surface, the `jot` CLI.

## Read first

- `docs/plans/overview.md` — locked decisions, architecture, conventions
- `docs/plans/redesign.md` — the detailed spec of the current design
- `docs/plans/orchestration.md` — the workflow: a main agent, one background implementer, and your review

## Setup, once per clone

```sh
git config core.hooksPath .githooks
```

Git does not track `.git/hooks/`, so a clone does not inherit this and nothing warns you when it is
missing — the hooks simply stop running.

- **`pre-commit`** bumps `workspace.package.version`'s letter on any commit that changes what
  `cargo build` produces, and leaves docs-only commits alone. See the Versioning bullet in
  `overview.md` for what it will and will not decide.
- **`post-commit`** compares the `jot` on your PATH with the version you just committed and tells
  you when they differ. It does not install by default, because a hook replacing a binary on your
  PATH is unwelcome the day you are bisecting. Opt in with `git config jot.autoInstall true`.

Because the letter moves on every commit that changes the build, "installed ≠ committed" means
exactly "your PATH is stale". To refresh by hand:

```sh
cargo install --path crates/jot-cli --locked
```

## Rules

- Locked decisions in `overview.md` are locked. Found a good reason to revisit one? Stop and ask.
- Surfaces never touch the filesystem or SQLite. Everything goes through `jot-core`.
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
  in `orchestration.md` decides.
