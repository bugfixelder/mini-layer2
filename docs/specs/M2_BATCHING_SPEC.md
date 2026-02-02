# M2 Batching Spec — Batch Format & Replay

## Purpose
Define batch structure and replay procedure for verification.

## Inputs / Outputs
Inputs:
- ordered tx list T[]
- metadata (batch_id, prev_state_root, etc.)
Outputs:
- batch payload P (canonical encoding)
- replay procedure to reproduce new root

## Lifecycle (prototype)
1) build payload P from metadata + T[]
2) decode(P) => metadata + T[]
3) execute STF(S0, T[]) => R1
4) store P for replay
5) pass (prev_root, P, R1) into commitment (M3)

## Data formats
All canonical encoding rules live in:
- docs/architecture/DATA_FORMATS.md

## Acceptance Criteria
- AC-1: Codec roundtrip: encode->decode preserves exact tx order and values.
- AC-2: Replay: (S0 + P) is sufficient to reproduce R1.
- AC-3: Invalid P fails deterministically with specified error categories.

## Unknowns
- UNKNOWN-1: choose encoding option (canonical JSON vs binary)
- UNKNOWN-2: minimal required metadata set

## Changelog
- v0: initial draft
