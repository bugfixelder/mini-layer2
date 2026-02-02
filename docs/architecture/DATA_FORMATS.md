# Data Formats — MINI-LAYER2

## Purpose
Central place to define canonical formats to avoid nondeterminism.

## Canonical encoding (decision pending)
Option A: Canonical JSON
- sorted keys
- explicit number encoding rules
Option B: Binary encoding
- less ambiguity, more work

## Transaction shape (conceptual)
- type
- from
- to
- amount
- nonce

## Batch shape (conceptual)
- batch_id
- prev_state_root
- txs (ordered)
- metadata

## Determinism constraints
- tx order is authoritative
- stable serialization rules
- explicit integer bounds

## Unknowns
- address representation
- hash function selection
