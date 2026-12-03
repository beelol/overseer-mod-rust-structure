# Rust structure, an Overseer mod

Agents write Rust as small crates that can each be shipped alone, with files named for what they do, functions that read as plain steps, shared code reused instead of copied, and tests kept with their feature.

It is a text mod: [rules.md](rules.md) holds every rule with its reason, and Overseer adds it to the system instructions of agents' turns. It runs no program and changes no setting. The rules apply only when an agent works on Rust, and a repository's own documented layout comes first.

## Install

In Overseer's Mods list, turn on **Rust structure**, or install `github.com/beelol/overseer-mod-rust-structure@v1.1.0`. Once on, it applies to every agent's turns.

## The layout it asks for

```text
Cargo.toml                 workspace: shared versions and metadata
core/
  config/                  core-config: shared building block
    src/lib.rs             what the crate is for, its modules, its public names
    src/load_settings.rs
    tests/test_settings_missing_file.rs
features/
  export/                  features-export: one capability, depends only on core crates
    src/lib.rs
    src/export_report.rs
    tests/test_export_writes_file.rs
    tests/test_error_folder_missing.rs
cli/                       thin app: options in, feature call, error and exit code out
```

## Checks

```sh
scripts/release/licenses check                 # reuse lint and the licence report, with beelol/license-check
gitleaks git . --config .gitleaks.toml         # secrets in every commit
```

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

Third-party: none; every rule was written for this mod. Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md).
