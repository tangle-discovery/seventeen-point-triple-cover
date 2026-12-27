# Construction — C(17,7,3) covering (final)

A valid covering of every 3-subset of {1..17} by 7-point blocks, found by this run's simulated-annealing search (cov6, seed 555, ~4 minutes; see `search-notes.md`). **28 blocks: this does NOT beat the catalog record of 27** — it is this run's own verified construction, one block above the record, and the best this run found (later 27- and 26-block searches all failed; see `search-notes.md`). Every 3-subset was checked by brute force with this run's independent verifier: 680 of 680 covered, 0 uncovered (`verify-py.md`).

```json
{"blocks": [[3, 13, 17, 10, 5, 15, 2], [4, 8, 7, 12, 16, 10, 2], [12, 5, 14, 9, 2, 17, 7], [3, 2, 4, 5, 6, 1, 17], [7, 4, 17, 1, 9, 8, 10], [4, 16, 15, 1, 10, 17, 11], [3, 5, 10, 8, 14, 11, 7], [13, 7, 12, 3, 11, 1, 2], [15, 16, 3, 14, 8, 2, 1], [6, 7, 17, 12, 2, 9, 15], [12, 16, 5, 10, 6, 3, 4], [9, 5, 8, 6, 16, 13, 2], [6, 4, 9, 7, 11, 3, 15], [12, 8, 11, 4, 15, 9, 5], [2, 10, 9, 4, 1, 5, 3], [9, 12, 8, 14, 3, 17, 15], [7, 5, 1, 14, 16, 15, 6], [13, 14, 11, 10, 2, 15, 4], [3, 17, 13, 16, 9, 7, 11], [17, 11, 12, 14, 1, 10, 16], [9, 10, 1, 12, 13, 15, 16], [16, 8, 17, 2, 5, 6, 11], [3, 8, 6, 15, 13, 14, 4], [7, 14, 9, 13, 16, 5, 4], [8, 13, 6, 5, 12, 1, 11], [4, 1, 12, 13, 17, 6, 14], [1, 14, 9, 10, 11, 6, 2], [10, 7, 15, 8, 6, 13, 17]]}
```
