# Ticket 005: Expose --version flag in urirun-flow CLI (#6)

- **ID**: ticket-005
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Expose `-V` / `--version` CLI version introspection on `urirun-flow` (`urirun_flow/cli.py`) using package metadata / `VERSION` and cover it with unit tests (`tests/test_cli_version.py`) to resolve `PYTHON-DIST-002` (closes #6).

## Acceptance criteria

- [x] AC-01: `urirun-flow --version` and `-V` print `urirun-flow <version>` and exit `0`.
- [x] AC-02: `tests/test_cli_version.py` and the full repository test suite pass; `PYTHON-DIST-002` is cleared and `./project/governance-check.sh` passes.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
