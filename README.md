# Best One Line of Python

[![Rank](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/imusic-487/best-one-line-of-python/rank.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
[![Reward](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875/imusic-487/best-one-line-of-python/reward.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
[![make.fun](https://make.fun/badge/u-mfnakmal-best-one-line-of-python-04eb5875.svg)](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)

One line of Python that computes π from the Basel problem — the sum of
reciprocal squares converges to π²/6, so the square root of six times
that sum is π. No imports, no input, 50 characters.

```python
print((6*sum(1/i**2 for i in range(1,10**7)))**.5)
```

Output:

```
3.1415925580968214
```

π to 7 decimal places, in about a second. `main.py` writes this line to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (falling back to a repo-relative
`output/` directory only if that fails).

Entry for the [Best One Line of Python](https://make.fun/bounty/u-mfnakmal-best-one-line-of-python-04eb5875)
bounty on [make.fun](https://make.fun).
