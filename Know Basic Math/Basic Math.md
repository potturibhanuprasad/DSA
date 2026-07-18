# Count Digits Using `log10(n)` in Python

## Problem

Given a positive integer `n`, count how many digits it contains.

Example:

- `7` → 1 digit
- `56` → 2 digits
- `78654` → 5 digits

A common Python solution is:

```python
cnt = int(math.log10(n)) + 1
```

---

## Code

```python
import math

n = 78654
cnt = int(math.log10(n)) + 1

print(cnt)   # 5
```

---

## How Does It Work?

`math.log10(n)` returns the power to which 10 must be raised to get `n`.

Examples:

```python
math.log10(10)     # 1
math.log10(100)    # 2
math.log10(1000)   # 3
```

For non-powers of 10:

```python
math.log10(345)    # 2.537...
```

Notice:

- `345` has **3 digits**
- `log10(345)` is between **2 and 3**

The integer part is `2`, and adding `1` gives `3`.

---

## Mathematical Proof

Any number with `d` digits satisfies:

```text
10^(d-1) ≤ n < 10^d
```

Taking `log10`:

<FunctionsSequencesGraphsLearningBlock type_id=
