# M0 Scope — MINI-LAYER2

## Purpose
Freeze what “Mini Layer2” means here to prevent scope creep.

## Demo outcome (must prove by M3)
- Deterministic execution (STF)
- Batching with defined ordering and encoding
- Commitment + replay verification procedure (mock acceptable)

## In scope
- toy state + tx model
- STF definition and failure handling
- batch format and replay plan
- commitment format and verification procedure
- explicit trust assumptions

## Out of scope (early milestones)
- fraud proofs / zk proofs
- decentralized sequencer
- production P2P / networking
- full bridge correctness/economics
- production security hardening

## Acceptance Criteria
- AC-1: same (S0, batch) => same final root
- AC-2: batch encoding roundtrip preserves order and data
- AC-3: commitment verification procedure is reproducible and deterministic

## Unknowns / Questions
- UNKNOWN-1: fail-fast vs skip-invalid?
- UNKNOWN-2: state root = hash(canonical state) vs merkle root?
- UNKNOWN-3: encoding choice (canonical JSON vs binary)?

## Changelog
- v0: initial scope
