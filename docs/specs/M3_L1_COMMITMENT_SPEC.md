# M3 L1 Commitment Spec — Commitment & Verification (Mockable)

## Purpose
Define a commitment that can be verified by replay.

## Commitment (recommended v0)
Commit (prev_root, batch_hash, new_root):
- commitment = H(prev_root || batch_hash || new_root)

Where:
- batch_hash = H(batch_payload)
- new_root = result of STF replay from S0 using batch_payload

## Verification procedure
Given:
- S0 (or prev_root + a way to get S0 in prototype)
- batch payload P
Compute:
- batch_hash = H(P)
- new_root = replay STF(S0, decode(P))
Check:
- commitment matches H(prev_root || batch_hash || new_root)

## Data availability assumption
- Prototype assumes batch payload is available locally (mock DA).

## Acceptance Criteria
- AC-1: Commitment is reproducible and deterministic.
- AC-2: Verifier can recompute and match commitment using documented inputs only.
- AC-3: Failure cases are explicit: missing payload, decode failure, replay mismatch.

## Unknowns
- UNKNOWN-1: choose concrete hash function at M4 time
- UNKNOWN-2: define how verifier obtains S0/prev_root mapping in prototype

## Changelog
- v0: initial draft
