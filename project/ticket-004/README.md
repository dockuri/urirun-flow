# Ticket 004: Add urirun_flow/** to application.ownedPaths (#7)

- **ID**: ticket-004
- **Owner**: unresolved:human
- **Status**: IN_PROGRESS
- **Workflow state**: EDIT
- **Created**: 2026-12-08

## Goal and scope

Extend `coordination.workstreams.application.ownedPaths` in `.governance/manifest.json` with `urirun_flow/**` so application tickets can update `urirun_flow/cli.py` and unblock issue #6 (closes #7).

## Acceptance criteria

- [x] AC-01: `.governance/manifest.json` declares `urirun_flow/**` under `coordination.workstreams.application.ownedPaths` while preserving `manifest.base.json` extension rules.
- [x] AC-02: `work_start_check.py --workstream application --path urirun_flow/cli.py` exits `0` and `./project/governance-check.sh` passes.

## Tracking boundary

This directory contains the minimal reviewed intent. Optional participant prose
and raw command logs are not required delivery output.
