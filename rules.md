# Rust structure

Follow these rules when you write or change Rust code. They do not apply to other work. If the repository has its own documented layout, follow that layout and use these rules for what it leaves open. Apply them to the code you are adding or changing; do not reorganize unrelated code.

## Crates

- Split a workspace into three layers: `core/<name>` for shared building blocks, `features/<name>` for one capability each, and a thin app crate such as `cli/` that connects them. Each part can then be changed, tested and reused alone.
- Give each new capability its own feature crate. Adding or removing it then touches one folder and a few lines in the app.
- Name a package after its folder: `core/config` is `core-config`, `features/export` is `features-export`. The name says where the code is and what may depend on it.
- Let dependencies point one way: app, then features, then core. A feature crate never depends on another feature crate; move what both need into a core crate. This keeps every feature removable.
- Make each crate shippable alone: its own `Cargo.toml` with a one-line description, only the dependencies it uses, and a build and tests that pass with `cargo test -p <crate>`. Another project can then take that crate without the rest.
- Keep heavy dependencies (database, network, terminal) out of crates that only define types or logic. Put them in a separate crate or behind an optional Cargo feature, so users do not pay for what they do not use.
- Pass in what belongs to one app, such as paths, names, addresses and limits, through arguments, a config struct or a trait. A crate with one app's values built in cannot be reused.
- When crates share a version, edition, licence or dependency version, set it once in the workspace `Cargo.toml`. They then cannot drift apart.

## Files and names

- Put one operation, command or main type in each file, and name the file after it: `resize_image.rs`, `parse_invoice.rs`, `session_store.rs`. A reader finds code from the file list alone.
- Never create `utils.rs`, `helpers.rs`, `misc.rs` or `common.rs` in source code. Name the file or crate after what its code does; catch-all files hide code and invite second copies.
- When several files share a subject, group them in a folder named for it, such as `handlers/storage/` and `handlers/network/`. Related code stays together as the list grows.
- Keep `lib.rs` and `mod.rs` short: a `//!` line saying what the crate or module is for, the `mod` lines, and the `pub use` lines. They work as a table of contents, and the logic lives in named files.
- Keep the app crate thin: each command's file reads its options, turns them into the feature crate's own plain arguments struct, and calls the feature. Feature crates do not depend on the command-line parser, so any other app can call them.

## Reuse

- Before writing a function, search the workspace for one that already does the job, and call or extend it. Two versions of one behavior drift apart.
- When a second place needs the same logic, move it to a named function in a core crate and call it from both places. Never paste it or rewrite it under another name.
- Implement each kind of side effect, such as writing a file, starting a process or uploading, once in a core crate. When several features run the same kinds of steps, have them return the steps as data and let one shared executor run them; that also gives dry runs and easy tests.
- Add a new variant by implementing the existing trait in its own file and registering it in one place. Do not copy a neighbouring implementation's shared parts.

## Public API and errors

- Re-export the few types and functions callers need at the crate root, and keep the rest private or `pub(crate)`. A small surface is easier to keep stable.
- Return `Result` from library code for anything that can fail. Do not panic, print errors or exit there; only the app's `main` prints the error and sets the exit code. Callers can then decide what a failure means.
- Say in each error what failed and on what, such as "failed to copy A to B". The message is then enough to act on.
- Give a library its own small error type when callers must tell failures apart; plain context on a general error type is enough in app code.

## Tests

- Put tests in separate files in the crate's `tests/` folder, not in `#[cfg(test)]` modules inside source files. Source files stay short, and tests use the crate as its callers do.
- Test one behavior per file and name the file after it: `test_<subject>_<behavior>.rs`, and `test_error_<failure>.rs` for failures. The file list then shows what is covered.
- Test through the public API. If a private function seems to need its own test, test it through its caller, or move it to a core crate where it is public for a real reason.
- Put setup that several tests share in `tests/common/mod.rs`. It is the one place a `common` name is right, because Cargo does not run it as a test.
- Use real temporary folders and small stand-in programs instead of mocks, and check the result on disk or in the output. The test then proves what the user gets.
- Test the app by running its built binary, with those tests grouped by command. This covers option parsing, messages and exit codes.

## Before you finish

- Check that you added no second copy of an existing function, no catch-all file, no test inside a source file and no dependency from one feature to another.
- Run `cargo fmt`, `cargo clippy` with warnings as errors, and the tests of each crate you changed.
