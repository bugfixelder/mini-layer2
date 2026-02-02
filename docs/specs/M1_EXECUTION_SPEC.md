# M1 Execution Spec — Deterministic State Transition

## Purpose
Define deterministic STF for a toy L2.

## Scope
In scope:
- toy state
- tx validation + apply rules
- explicit failure handling
Out of scope:
- mempool, networking, proofs

## Inputs / Outputs
Inputs:
- initial state S0
- ordered tx list T[]
Outputs:
- final state S1
- state root R1 derived from S1

## Toy state (v0)
- balances[address] : uint
- nonces[address] : uint

## Tx type (v0)
Transfer(from, to, amount, nonce)

## Validation rules
- amount > 0
- nonce == expected nonce for from
- balances[from] >= amount

## Apply rules
- balances[from] -= amount
- balances[to] += amount
- nonces[from] += 1

## Failure handling (choose one)
- Option A: fail-fast (stop at first invalid tx)
- Option B: skip-invalid (record error, continue)
Decision pending: UNKNOWN-1

## Determinism constraints
- no time/randomness
- stable ordering for serialization
- explicit numeric bounds/encoding rules

## Acceptance Criteria
- AC-1: Replay determinism: STF(S0, T[]) yields identical S1 and R1 across runs.
- AC-2: Failure handling is deterministic and testable.
- AC-3: State root derivation is deterministic given S1.

## Unknowns
- UNKNOWN-1: pick failure mode A or B
- UNKNOWN-2: canonical address format
- UNKNOWN-3: state root derivation method

## Changelog
- v0: initial draft
