# verify.py — independent covering verifier

Independent exhaustive coverage check.

```python
#!/usr/bin/env python3
"""Verify a covering design: every 3-subset of 1..17 in at least one block.
usage: verify.py file_with_blocks  (one block per line, ints, or JSON {"blocks":[[..]]})
"""
import itertools, json, sys

def load(path):
    txt = open(path).read().strip()
    if txt.startswith("{"):
        blocks = json.loads(txt)["blocks"]
    else:
        blocks = [[int(x) for x in l.split()] for l in txt.splitlines() if l.strip()]
    return blocks

def main():
    blocks = load(sys.argv[1])
    pts = range(1, 18)
    for b in blocks:
        assert len(b) == 7 and len(set(b)) == 7 and all(1 <= x <= 17 for x in b), f"bad block {b}"
    cov = {t for b in blocks for t in itertools.combinations(sorted(b), 3)}
    missing = [t for t in itertools.combinations(pts, 3) if t not in cov]
    print(f"blocks={len(blocks)} uncovered={len(missing)}")
    if missing:
        print("MISSING:", missing[:20])
        sys.exit(1)
    print("VALID COVERING")

if __name__ == "__main__":
    main()
```
