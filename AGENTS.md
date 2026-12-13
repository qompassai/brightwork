# AGENTS.md

## What this repo is

Brightwork is a local-first still-image finishing library in Rust:
matting, inpainting, and face finishing behind a provider trait, with
a hash-pinned ONNX model manager. It is built to embed as finishing
tools inside media producers — Superpose embeds it as its
still-image finishing stage.

## Status (from README.md)

The crates.io name `brightwork` was claimed on 2026-10-25 at version
0.1.0 with the name-reservation crate seeded here. The library itself
is under construction in its build tree and lands in this repository
as it is built. What is in this repository today is the reservation
crate, the licence, and the README note — not the finished library.
Do not describe the library as present or finished here.

## Layout

- `src/` — the reservation crate's source.
- `Cargo.toml` — package `brightwork`, version 0.1.0, edition 2024,
  Apache-2.0.
- `LICENSE` — Apache-2.0.
- `flake.nix` — devShell only today (see below).

## Build / verify (from flake.nix)

- `nix flake check` is the gate the flake provides today; it builds
  the pinned devShell.
- Cargo on the host remains the build path until the package-build
  blocker clears: `Cargo.lock` is not tracked in this repo, so crane
  cannot vendor from a tracked lock inside the sandbox.
- Nixpkgs is pinned to the same revision across the estate.

## Conventions

- No `.agents/memory/` or skills directory is shown in this repo's
  root listing; check before assuming one exists.
