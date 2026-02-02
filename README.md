# MINI-LAYER2 (Spec-first Prototype)

## What this repo is
A mini Layer2 / rollup-like prototype focused on:
- deterministic state transition (STF)
- batching
- commitment + replay verification (mockable)

## What this repo is NOT (early)
- no fraud/zk proofs
- no decentralized sequencer
- no production networking
- no full bridge security/economics

## Where to start
1) Read knowledge:
- docs/knowledge/BLOCKCHAIN_PRIMER.md
- docs/knowledge/ROLLUP_FLOW_OVERVIEW.md
- docs/knowledge/STATE_TRANSITION_MODEL.md

2) Read scope/specs:
- docs/specs/M0_SCOPE.md
- docs/specs/M1_EXECUTION_SPEC.md
- docs/specs/M2_BATCHING_SPEC.md
- docs/specs/M3_L1_COMMITMENT_SPEC.md

3) Antigravity infra (for agent work):
- .antigravity/agent/skills/core/ag-constitution.md
- .antigravity/agent/skills/router/ag-router.md
- .antigravity/agent/runtime/SESSION_STATE.md

## Workflow (recommended)
- M0–M3: docs/specs only
- Move to M4 only when specs are reviewed and confirmed
- M5: curate decisions/pitfalls based on what actually happened
