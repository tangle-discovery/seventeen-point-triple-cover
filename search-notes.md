# Search notes: C(17,7,3) attempt at 26 blocks — final

## Setup

- Goal: 7-point blocks on points 1..17 covering all C(17,3) = 680 triples, using at most 26 blocks. Catalog record: 27 blocks (La Jolla Covering Repository archive, improvement dated 2004-07-21; lower bound 25).
- Independent verifier: every 3-subset checked by brute force; script `verify.py` (see code page `verify-py.md`).

## What we ran, and what it gave

1. **Cycle-based simulated annealing in C** (`cov5`, then `cov6` with cross-block point swaps and stuck-kicks; code page `cov6-c.md`): ~1.1M moves/second per process, reheating cycles, restarts from best with perturbation.
   - **28 blocks: FULL COVER FOUND** (cov6, seed 555, ~4 minutes, 2.0M moves). Verified 0 uncovered — this run's delivered construction (`construction.json.md`).
   - **27 blocks: plateau at 3 uncovered triples.** Three independent long runs (best schedules, different seeds), up to 1.07 BILLION moves each — none reached 0. Consistent across every seed tried; 28 was reached easily, 27 was not. The annealer is weaker than the methods behind the published 27-block record.
   - **26 blocks: never approached 0.**
2. **Exact SAT search** (`sat.py`, code page `sat-py.md`): one variable per 7-subset (19,448 variables), 680 coverage clauses, sequential-counter "at most B blocks" (1.07M clauses), CaDiCaL 1.5.3 via python-sat. SAT answer = verified covering; UNSAT = proof none exists; no answer = no information.
   - At most 26: 7 parallel runs, ~40 minutes wall each, stopped at the run's deadline with **no verdict delivered** (still solving). No result, no impossibility proof.
   - At most 27: one run, likewise stopped without a verdict.

## Outcome

The 26-block goal was **not achieved**. The delivered construction has 28 blocks — valid (every 3-subset covered), verified by this run's own brute-force checker, but one block ABOVE the record of 27, so it cannot count as an improvement. The question whether C(17,7,3) ≤ 26 remains open, exactly as before this run.

## Measurement against the registered prediction

The 28-block covering misses the improvement target of at most 26 blocks.

## What is unknown

- Whether a 26-block covering exists (lower bound 25 does not rule it out; this run did not resolve it — the SAT runs were cut off without verdicts, and annealing never got below 3 uncovered even at 27 blocks).
