# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

A personal learning repository for working through *The Rust Programming Language* book. Each top-level directory is one chapter's project: `hello_cargo` (ch. 1), `guessing_game` (ch. 2), `variables` (ch. 3). New chapters will be added as new sibling directories.

## Layout: independent crates, not a workspace

There is **no top-level `Cargo.toml`**. Each subdirectory is a standalone Cargo crate (edition 2024). All `cargo` commands must be run from inside the relevant crate directory:

```
cd guessing_game && cargo run
cd hello_cargo  && cargo build
cd variables    && cargo check
```

`cargo test` works the same way per-crate. There are no tests yet.

## A `cargo new` gotcha

`cargo new` creates a `.git` directory by default, which would make each new crate a nested repo inside the outer `LearningRust` repo. When adding a new chapter project, use `cargo new <name> --vcs none` (or `rm -rf <name>/.git` after the fact) so the outer repo can track its contents normally.
