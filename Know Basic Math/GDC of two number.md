# Find GCD of Two Numbers (Euclidean Algorithm)

## Problem Statement

Given two integers `a` and `b`, find their **Greatest Common Divisor (GCD)**.

The **GCD** is the largest positive integer that divides both numbers without leaving any remainder.

### Example

```text
Input:
a = 20
b = 15

Output:
5
```

Explanation:

```
Factors of 20 = 1, 2, 4, 5, 10, 20
Factors of 15 = 1, 3, 5, 15

Greatest Common Factor = 5
```

---

# Approach 1: Brute Force

## Intuition

Check every number from `1` to `min(a, b)`.

If a number divides both numbers, update the answer.

The last common divisor found will be the GCD.

## Python Code

```python
def find_gcd(a, b):
    gcd = 1

    for i in range(1, min(a, b) + 1):
        if a % i == 0 and b % i == 0:
            gcd = i

    return gcd


print(find_gcd(20, 15))
```

### Complexity

```
Time  : O(min(a, b))
Space : O(1)
```

---

# Approach 2: Better

## Intuition

Instead of checking from `1` upwards,

start from the largest possible divisor:

```
min(a, b)
```

The first common divisor we find is the answer.

This avoids unnecessary iterations in many cases.

## Python Code

```python
def find_gcd(a, b):

    for i in range(min(a, b), 0, -1):

        if a % i == 0 and b % i == 0:
            return i

    return 1


print(find_gcd(20, 15))
```

### Complexity

```
Time  : O(min(a, b))
Space : O(1)
```

Although the complexity remains the same, it usually performs better in practice because it exits early.

---

# Approach 3: Optimal (Euclidean Algorithm)

## Intuition

This is the approach used in interviews and production code.

Instead of checking every factor, we use a mathematical property.

```
gcd(a, b)
=
gcd(b, a % b)
```

The GCD never changes after replacing the larger number with its remainder.

---

# Why Does This Work?

Suppose

```
a = 20
b = 15
```

We know

```
20 = 15 × 1 + 5
```

So,

```
20 % 15 = 5
```

Now compare:

```
gcd(20, 15)
```

and

```
gcd(15, 5)
```

Common divisors of **20 and 15**

```
1
5
```

Common divisors of **15 and 5**

```
1
5
```

Exactly the same.

So,

```
gcd(20, 15)
=
gcd(15, 5)
```

This works for every pair of numbers.

---

# Dry Run

Find GCD of

```
20
15
```

### Step 1

```
20 % 15 = 5
```

Now

```
gcd(20,15)

↓

gcd(15,5)
```

---

### Step 2

```
15 % 5 = 0
```

Now

```
gcd(15,5)

↓

gcd(5,0)
```

---

### Step 3

One number becomes zero.

The other number is the answer.

```
GCD = 5
```

---

# Optimal Python Code

```python
def find_gcd(a, b):

    while b != 0:
        a, b = b, a % b

    return a


print(find_gcd(20, 15))
```

Output

```text
5
```

---

# How This Code Works

Initially

```python
a = 20
b = 15
```

### First Iteration

```python
a, b = b, a % b
```

becomes

```python
a = 15
b = 5
```

---

### Second Iteration

Again

```python
a, b = b, a % b
```

becomes

```python
a = 5
b = 0
```

Now

```python
while b != 0
```

becomes false.

Return

```python
return a
```

which is

```
5
```

---

# Why Is This Optimal?

Every iteration makes the numbers much smaller.

Instead of checking every divisor, we repeatedly calculate the remainder.

This dramatically reduces the number of operations.

For example,

Finding GCD of

```
987654321
123456789
```

takes only a few iterations.

---

# Edge Cases

### 1. Both numbers are equal

```python
find_gcd(10, 10)
```

Output

```
10
```

---

### 2. One number is zero

```python
find_gcd(0, 15)
```

Output

```
15
```

Because every number divides zero.

---

### 3. Both numbers are zero

```python
find_gcd(0, 0)
```

Mathematically undefined.

In interviews, clarify this with the interviewer or handle it separately.

---

### 4. Prime Numbers

```python
find_gcd(13, 17)
```

Output

```
1
```

---

### 5. One Number Divides the Other

```python
find_gcd(24, 8)
```

Output

```
8
```

---

# Complexity Analysis

| Approach | Time | Space |
|----------|------|-------|
| Brute Force | O(min(a, b)) | O(1) |
| Better | O(min(a, b)) | O(1) |
| Euclidean Algorithm | **O(log(min(a, b)))** | O(1) |

---

# Interview Tip

Most interviewers expect the **Euclidean Algorithm**.

Always remember this identity:

```
gcd(a, b)
=
gcd(b, a % b)
```

This single mathematical observation reduces the complexity from **O(n)** to **O(log n)**.

---

# Key Takeaways

- Brute force checks every possible divisor.
- Better approach starts from the largest possible divisor.
- Euclidean Algorithm uses the property:

```
gcd(a, b) = gcd(b, a % b)
```

- The remainder operation quickly reduces the problem size.
- Time Complexity is **O(log n)**, making it the preferred solution in interviews and production code.
