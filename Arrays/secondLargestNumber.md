# Second Largest Element in an Array

## Problem Statement

Given an array of `N` integers, find the **second largest distinct element** in the array.

If no second largest distinct element exists, return `-1`.

---

## Input Format

- First line contains an integer `N`.
- Second line contains `N` space-separated integers.

## Output Format

Print the second largest distinct element.

If it does not exist, print `-1`.

---

## Constraints

- `2 <= N <= 10^5`
- `-10^9 <= arr[i] <= 10^9`

---

## Sample Input 1

```text
6
12 35 1 10 34 1
```

## Sample Output 1

```text
34
```

### Explanation

- Largest element = `35`
- Second largest distinct element = `34`

---

## Sample Input 2

```text
5
10 10 10 10 10
```

## Sample Output 2

```text
-1
```

### Explanation

All elements are identical, so no second largest distinct element exists.

---

## Optimal Approach

Maintain two variables:

- `large` → largest element seen so far
- `second_large` → second largest distinct element seen so far

For each element:

1. If the current element is greater than `large`
   - Update `second_large = large`
   - Update `large = current_element`

2. Else if the current element is greater than `second_large`
   and different from `large`
   - Update `second_large`

---

## Python Solution

```python
def second_largest(arr):
    large = float('-inf')
    second_large = float('-inf')

    for num in arr:
        if num > large:
            second_large = large
            large = num
        elif num > second_large and num != large:
            second_large = num

    return -1 if second_large == float('-inf') else second_large


n = int(input())
arr = list(map(int, input().split()))

print(second_largest(arr))
```

---

## Dry Run

Input:

```text
[5, 12, 8, 10]
```

| Element | Largest | Second Largest |
|----------|----------|----------|
| 5 | 5 | -∞ |
| 12 | 12 | 5 |
| 8 | 12 | 8 |
| 10 | 12 | 10 |

Result:

```text
10
```

---

## Complexity Analysis

| Metric | Complexity |
|----------|----------|
| Time Complexity | O(N) |
| Space Complexity | O(1) |

---

## Key Insight

The condition:

```python
elif num > second_large and num != large:
```

ensures that duplicate occurrences of the largest element are ignored while correctly maintaining the second largest distinct element.
