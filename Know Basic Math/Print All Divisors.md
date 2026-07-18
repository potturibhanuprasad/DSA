# Print All Divisors of a Number

## Problem Statement

Given an integer `N`, return all of its divisors.

A divisor is a number that divides `N` without leaving a remainder.

### Example 1

```text
Input:
N = 36

Output:
[1, 2, 3, 4, 6, 9, 12, 18, 36]
```

### Example 2

```text
Input:
N = 12

Output:
[1, 2, 3, 4, 6, 12]
```

---

# Approach 1: Brute Force

## Intuition

The simplest approach is to check every number from **1 to N**.

If a number divides `N`, then it is a divisor.

## Python Code

```python
class Solution:

    def getDivisors(self, N):

        divisors = []

        for i in range(1, N + 1):

            if N % i == 0:
                divisors.append(i)

        return divisors


obj = Solution()

print(obj.getDivisors(36))
```

### Complexity

```
Time  : O(N)
Space : O(K)

K = Number of divisors
```

---

# Why Can We Optimize?

Suppose

```
N = 36
```

The divisors are

```
1  2  3  4  6  9  12  18  36
```

Look carefully.

```
1 × 36 = 36

2 × 18 = 36

3 × 12 = 36

4 × 9 = 36

6 × 6 = 36
```

Notice something?

Every divisor has a **pair**.

```
1 ↔ 36

2 ↔ 18

3 ↔ 12

4 ↔ 9

6 ↔ 6
```

This means if we find one divisor,

we automatically know another divisor.

---

# Key Observation

We never need to search beyond **√N**.

Why?

Suppose

```
36
```

Square root

```
√36 = 6
```

Every divisor after `6`

already has a matching divisor before `6`.

Example

```
9
```

We never need to check `9`.

Because when we checked

```
4
```

we already found

```
36 / 4 = 9
```

Similarly,

checking

```
2
```

automatically gives

```
18
```

Therefore,

instead of checking

```
1 → 36
```

we only check

```
1 → 6
```

This reduces the number of iterations dramatically.

---

# Optimal Approach

## Intuition

Loop only until **√N**.

Whenever `i` divides `N`

```
i
```

is a divisor.

Its pair

```
N // i
```

is also a divisor.

So add both.

---

# Dry Run

```
N = 36
```

Square root

```
6
```

### i = 1

```
36 % 1 = 0
```

Add

```
1
36
```

Current answer

```
[1, 36]
```

---

### i = 2

```
36 % 2 = 0
```

Add

```
2
18
```

Current answer

```
[1, 36, 2, 18]
```

---

### i = 3

```
36 % 3 = 0
```

Add

```
3
12
```

Current answer

```
[1, 36, 2, 18, 3, 12]
```

---

### i = 4

```
36 % 4 = 0
```

Add

```
4
9
```

---

### i = 5

Not divisible.

---

### i = 6

```
36 % 6 = 0
```

Here

```
6 == 36 // 6
```

Both are the same divisor.

So add only once.

---

# Why Do We Write This?

```python
if i != N // i:
```

Consider

```
N = 36
```

When

```
i = 6
```

Then

```
36 // 6 = 6
```

Without this condition,

we would add

```
6
6
```

which creates duplicates.

Hence,

```python
if i != N // i:
```

ensures duplicate divisors are not added.

---

# Optimal Python Code

```python
import math


class Solution:

    def getDivisors(self, N):

        divisors = []

        for i in range(1, math.isqrt(N) + 1):

            if N % i == 0:

                divisors.append(i)

                if i != N // i:
                    divisors.append(N // i)

        return sorted(divisors)


obj = Solution()

print(obj.getDivisors(36))
```

Output

```text
[1, 2, 3, 4, 6, 9, 12, 18, 36]
```

---

# Why Do We Sort?

During traversal,

the divisors are found in pairs.

Example

```
[1, 36, 2, 18, 3, 12, 4, 9, 6]
```

This is not sorted.

Using

```python
sorted(divisors)
```

produces

```
[1, 2, 3, 4, 6, 9, 12, 18, 36]
```

---

# Edge Cases

### Perfect Square

```
N = 49
```

Output

```
1 7 49
```

Notice

```
7 × 7 = 49
```

Add `7` only once.

---

### Prime Number

```
N = 13
```

Output

```
1 13
```

---

### N = 1

Output

```
1
```

---

### Large Number

Even for

```
N = 10^12
```

we only iterate until

```
√N = 10^6
```

which is much faster than checking all numbers.

---

# Complexity Analysis

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(N) | O(K) |
| Optimal | **O(√N)** | O(K) |

Where:

- **N** = Input number
- **K** = Number of divisors

---

# Interview Tip

The key observation is:

> **Divisors always occur in pairs.**

If

```
i
```

is a divisor,

then

```
N / i
```

is also a divisor.

Therefore,

checking only until **√N** is enough.

---

# Key Takeaways

- Brute force checks every number from **1 to N**.
- Divisors always appear in **pairs**.
- Only iterate up to **√N**.
- Add both `i` and `N // i`.
- Avoid duplicates for perfect squares using:

```python
if i != N // i:
```

- Sort the result before returning if ordered output is required.
