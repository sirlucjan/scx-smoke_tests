# scx crates.io smoketest

This repository contains a simple GitHub Actions workflow used to validate that published `sched-ext/scx` crates can still be installed directly from crates.io using:

```bash
cargo install <crate> --locked
```

## Why does this exist?

Workspace builds are not enough to guarantee that published crates actually work when installed from crates.io.

This smoketest was created after several regressions were discovered where:

* `cargo build` succeeded inside the workspace
* CI pipelines were green
* but `cargo install` from crates.io failed

Examples included:

* broken relative paths in `build.rs`
* packaging differences between workspace builds and crates.io tarballs
* isolated publish/install failures hidden by workspace dependency resolution
* missing standalone BPF sources during packaging verification

## What does this test?

The workflow periodically performs:

```bash
cargo install <crate> --locked
```

for multiple published `scx` crates on a clean GitHub Actions runner.

This simulates a real user environment much more accurately than a normal workspace build.

## Tested crates

Currently tested crates include:

* scx_beerland
* scx_bpfland
* scx_cake
* scx_chaos
* scx_cosmos
* scx_flash
* scx_flow
* scx_forge
* scx_lavd
* scx_layered
* scx_loader
* scx_mlfq
* scx_p2dq
* scx_pandemonium
* scx_rustland
* scx_rusty
* scx_tickless
* scxctl
* scxtop
* scxtui
* scx_forge_agent
* scx_characterize

## Workflow schedule

The smoketest runs:

* manually via `workflow_dispatch`
* automatically every Monday

## Why this matters

A successful workspace build does **not** guarantee that:

```bash
cargo install <crate>
```

works for downstream users.

This workflow helps detect:

* packaging regressions
* missing crate sources
* broken `build.rs` assumptions
* crates.io publish inconsistencies
* dependency/version skew issues

before users encounter them.

## Requirements

The workflow installs:

* Rust stable toolchain
* clang / llvm
* libbpf development files
* libelf
* pkg-config
* libseccomp
* build-essential

to provide a realistic Linux build environment for BPF-based schedulers.
