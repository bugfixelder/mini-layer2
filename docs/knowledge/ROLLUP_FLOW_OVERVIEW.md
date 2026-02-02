# Rollup Flow Overview — MINI-LAYER2

## Minimal prototype flow
1) User creates L2 txs
2) Sequencer orders txs into a batch
3) Execute STF on (S0, batch) => (S1, R1)
4) Produce commitment (mock L1 ok)
5) Verifier replays batch to recompute R1 and verify commitment

## What this proves
- ordered execution
- deterministic state transition
- verifiable commitment via replay (even if L1 is mocked)

## Trust assumptions (prototype)
- centralized sequencer for ordering
- batch data available for verifier (mock DA)
