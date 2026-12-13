# CLAUDE.md

Read `AGENTS.md` first — it is the primary instruction file for this
repository. Do not assume another instruction file was auto-loaded.
If anything here conflicts with `AGENTS.md`, surface the conflict
instead of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- This repo today holds only the name-reservation crate, the licence,
  and the README note (see `AGENTS.md`); do not treat the finishing
  library itself as present here.
- Preferred verification route named in `flake.nix`: `nix flake
  check`, with Cargo on the host as the build path until the tracked-
  `Cargo.lock` blocker clears.
- No `.claude/skills/` directory or `.agents/memory/` directory is
  shown in this repo's root listing; do not assume either exists.
