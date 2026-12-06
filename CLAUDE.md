# Curiosity-Guide

_Last verified: 2026-12-06._

Curiosity learning guide: a content repo of Markdown (a README, a notes folder, a LICENSE). It has no code, build or tests.
Owner: Curiosity Corp (cmd-curiosity). Default branch: `main`.

## Build, test, run, ship

- There is no build, test or run step. No `.gitlab-ci.yml`, Makefile or package file exists, so there is no pipeline to gate a change.
- No deploy path. Nothing in this repo is served or published by it; overview's `REPOSITORY-INDEX.md` lists it as a static content repo.
- To edit: change the Markdown directly, commit on a branch, open an MR into `main`.

## Layout and traps

- `README.md`: title only.
- `notes/research.md`: a placeholder holding a single newline. It was added in `024fbc4`.
- `LICENSE`: MIT text with a 2022 NoteHive copyright line carried over from upstream. Keep it unless the owner decides otherwise.
- `REPOSITORY-INDEX.md` in overview says this repo "includes earlier Curiosity-Guide content". That content is not in this tree. Check the tree before assuming any guide text exists here.
- `docs/version-inventory.md` in overview lists this repo as static content with nothing pinned.

## Decisions and policy

- ADRs: none in this repo (no `docs/decisions` or `docs/adr`).
- Repo-specific policy: none found in the repo or its item.

## Fleet standards

Fleet standards live in `~/.claude/CLAUDE.md`. Ownership rules are in hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`. Do not copy them here.
