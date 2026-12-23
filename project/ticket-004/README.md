# Ticket 004: Ignore scripts/__pycache__ after !scripts/** in .gitignore

- **ID**: ticket-004
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-23

## Goal and scope

Add `scripts/**/__pycache__/` directly after `!scripts/**` in `.gitignore` so Python bytecode generated under `scripts/` is ignored (`wellmanifest/wellman#202`, `PLF-29711`).

## Acceptance criteria

- [x] AC-01: `git check-ignore -v scripts/__pycache__/probe.pyc` matches `scripts/**/__pycache__/`.
- [x] AC-02: `./project/governance-check.sh` passes with 0 errors.
