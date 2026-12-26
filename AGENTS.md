# nuncio

Level: Installed by others

Read [AGENTS.workflow.md](AGENTS.workflow.md) before starting. The project rules there apply to every agent.

For work under `rebuild/`, also follow [its guide](rebuild/AGENTS.md).

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/python.md`, `code/rust.md`, `code/shell.md`, `code/sql.md`, `code/typescript.md`.

## Commands

```bash
cargo fmt --all -- --check && cargo check-all && cargo test-all
```

## Map

`crates/` holds the library and daemon workspace. `.cargo/config.toml` defines the check and test aliases.

## Traps

Keep protocol and credential handling in the daemon. Use synthetic mail and calendars and pass the full test gate before committing.

## Differences

None.
