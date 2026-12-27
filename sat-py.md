# sat.py — exact SAT search for a B-block covering

One variable per 7-subset of {1..17} (19,448), one clause per triple (680 coverage clauses), sequential-counter "at most B" cardinality, CaDiCaL. A SAT answer is a verified covering; UNSAT would prove no B-block covering exists; UNKNOWN decides nothing.

```python
#!/usr/bin/env python3
# usage: python3 sat.py B seed timelimit_seconds outfile
import sys, time, itertools
# Use the installed python-sat package.
from pysat.formula import IDPool
from pysat.card import CardEnc, EncType
from pysat.solvers import Cadical153

B = int(sys.argv[1]); seed = int(sys.argv[2]); tl = int(sys.argv[3]); out = sys.argv[4]

pts = list(range(1, 18))
triples = list(itertools.combinations(pts, 3))
blocks = list(itertools.combinations(pts, 7))
pool = IDPool()
x = [pool.id(("b", i)) for i in range(len(blocks))]

cnf = []
tri_blocks = {t: [] for t in triples}
for i, b in enumerate(blocks):
    for t in itertools.combinations(b, 3):
        tri_blocks[t].append(x[i])
for t in triples:
    cnf.append(tri_blocks[t])
card = CardEnc.atmost(lits=x, bound=B, encoding=EncType.seqcounter, vpool=pool)
cnf.extend(card.clauses)

s = Cadical153(bootstrap_with=cnf, seed=seed)
start = time.time()
r = s.solve_limited()
while r is None and time.time() - start < tl:
    r = s.solve_limited()
if r:
    model = set(l for l in s.get_model() if l > 0)
    chosen = [blocks[i] for i in range(len(blocks)) if x[i] in model]
    cov = {t for b in chosen for t in itertools.combinations(b, 3)}
    assert len(chosen) == B and len(cov) == 680, (len(chosen), len(cov))
    with open(out, "w") as f:
        for b in chosen:
            f.write(" ".join(map(str, b)) + "\n")
    print("SAT", len(chosen))
else:
    print("UNKNOWN" if r is None else "UNSAT")
```
