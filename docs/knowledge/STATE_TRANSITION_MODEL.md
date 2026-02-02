# State Transition Model — MINI-LAYER2

## Purpose
Define a language-agnostic STF model.

## STF (abstract)
Input:
- S0 (initial state)
- T[] (ordered tx list)
Output:
- S1 (final state)
- R1 (state root derived from S1)

## Required properties
- Deterministic
- Replayable
- Explicit failure handling

## Suggested toy model (adjustable)
State:
- balances[address] : uint
- nonces[address] : uint

Tx:
- Transfer(from, to, amount, nonce)

Validation:
- amount > 0
- nonce matches expected
- sufficient balance

Apply:
- debit/credit balances
- increment nonce

Failure handling (choose later)
- fail-fast OR skip-invalid (must be specified in M1)

## Unknowns
- canonical address format
- state root derivation method
- serialization rules
