# Dutch National Flag Algorithm (Sort Colors)

## Problem Statement

Given an array containing only **0s, 1s, and 2s**, sort the array **in-place** without using any extra space.

Example:

```python
Input:  [2, 0, 2, 1, 1, 0]
Output: [0, 0, 1, 1, 2, 2]
```

---

# Naive Approach

A straightforward solution is to sort the array using Python's built-in sorting algorithm.

```python
nums.sort()
```

### Complexity

| Time | Space |
|------|-------|
| O(n log n) | O(1) or O(n) depending on the sorting algorithm |

Although this works, it does unnecessary comparisons because we already know there are only three distinct values.

As software engineers, whenever we know additional information about the data, we should try to use it to build a more efficient algorithm.

---

# Better Approach (Counting)

Another approach is counting the number of 0s, 1s, and 2s.

### Algorithm

1. Count all 0s.
2. Count all 1s.
3. Count all 2s.
4. Rewrite the array.

Example:

```python
Input:
[2,0,2,1,1,0]

Count:
0 -> 2
1 -> 2
2 -> 2

Result:
[0,0,1,1,2,2]
```

### Complexity

| Time | Space |
|------|-------|
| O(n) | O(1) |

This is much better than sorting.

However, we still traverse the array twice.

---

# Optimal Approach — Dutch National Flag Algorithm

This algorithm was proposed by **Edsger W. Dijkstra**.

It sorts the array in **one traversal** while using **constant extra space**.

---

# Core Idea

Instead of counting elements first, we divide the array into four regions.

```
---------------------------------------------------------
|   0's   |   1's   |   Unknown   |    2's              |
---------------------------------------------------------
0        low      mid           high                 n-1
```

Initially,

```
---------------------------------------------------------
|          Unknown Region                               |
---------------------------------------------------------
0                                                n-1
low
mid
high
```

The algorithm gradually shrinks the **Unknown Region** until every element is placed correctly.

---

# Understanding the Three Pointers

We maintain three pointers.

```python
low = 0
mid = 0
high = n - 1
```

### low

Represents the position where the next **0** should be placed.

Everything before `low` is already sorted.

```
[0 0 0 | ? ? ? ? ?]
 ^
low
```

---

### mid

Represents the current element being processed.

```
[0 0 | ? ? ? ? ?]
      ^
     mid
```

---

### high

Represents the position where the next **2** should be placed.

Everything after `high` is already sorted.

```
[? ? ? ? | 2 2]
           ^
         high
```

---

# Why Does This Algorithm Work?

The algorithm maintains these invariants throughout execution.

### Region 1

```
0 ..... low-1
```

Contains only **0s**

---

### Region 2

```
low ..... mid-1
```

Contains only **1s**

---

### Region 3

```
mid ..... high
```

Contains unknown values.

This is the only region we need to process.

---

### Region 4

```
high+1 ..... n-1
```

Contains only **2s**

---

# Case 1: Current Element is 0

```python
if nums[mid] == 0:
```

Example

```
2 0 1 2 1 0
  ^
 mid
```

A zero belongs to the beginning.

Swap it with `low`.

```python
nums[low], nums[mid] = nums[mid], nums[low]
```

Move both pointers.

```python
low += 1
mid += 1
```

### Why do we move both?

After swapping,

- the element before `low` is guaranteed to be 0
- the current position is already processed

There is no need to revisit it.

---

# Case 2: Current Element is 1

```python
elif nums[mid] == 1:
```

A one already belongs in the middle.

Nothing needs to be changed.

Simply move forward.

```python
mid += 1
```

---

# Case 3: Current Element is 2

```python
else:
```

A two belongs at the end.

Swap it with `high`.

```python
nums[mid], nums[high] = nums[high], nums[mid]
```

Decrease `high`.

```python
high -= 1
```

### Why DON'T We Increment mid Here?

This is one of the most important interview questions.

Consider

```
[1,2,0]
```

Pointers

```
mid = 1
high = 2
```

Swap

```
[1,0,2]
```

Now a **new element (0)** has arrived at `mid`.

We have never processed this element.

If we increment `mid`, we skip it.

That would produce an incorrect answer.

Therefore,

After swapping with `high`, we only move

```
high--
```

and inspect the new element again.

---

# Dry Run

Input

```python
[2,0,2,1,1,0]
```

Initially

```
low = 0
mid = 0
high = 5
```

---

### Step 1

Current = 2

Swap with high.

```
0 0 2 1 1 2
```

```
high = 4
```

mid stays.

---

### Step 2

Current = 0

Swap with low.

```
0 0 2 1 1 2
```

```
low = 1
mid = 1
```

---

### Step 3

Current = 0

Swap again.

```
0 0 2 1 1 2
```

```
low = 2
mid = 2
```

---

### Step 4

Current = 2

Swap with high.

```
0 0 1 1 2 2
```

```
high = 3
```

mid remains.

---

### Step 5

Current = 1

```
mid++
```

---

### Step 6

Current = 1

```
mid++
```

Loop ends.

Sorted array

```
[0,0,1,1,2,2]
```

---

# Why Is This Algorithm Efficient?

## Only One Traversal

Every element is processed at most once.

Time Complexity

```
O(n)
```

---

## No Extra Memory

Only three integer variables are used.

```
low
mid
high
```

Space Complexity

```
O(1)
```

---

## No Unnecessary Comparisons

Unlike merge sort or quicksort, we already know there are only three possible values.

The algorithm takes advantage of this knowledge.

This is an example of designing an algorithm based on **problem constraints**, rather than applying a generic sorting algorithm.

---

# Senior Software Engineer Perspective

A senior engineer doesn't just memorize algorithms—they recognize patterns.

The Dutch National Flag Algorithm is essentially a **partitioning algorithm**.

Whenever you encounter problems involving a **small fixed number of categories**, think about partitioning instead of sorting.

Ask yourself:

- Can I divide the array into regions?
- Can I process each element only once?
- Can I solve it in-place?
- Can multiple pointers help maintain invariants?

Thinking this way often leads to optimal solutions.

---

# Real-World Applications

## 1. Sorting Three Categories

Examples:

- Low, Medium, High priority tasks
- Beginner, Intermediate, Advanced users
- Red, Yellow, Green status values

---

## 2. Log Processing

Classify logs into:

```
INFO
WARNING
ERROR
```

Instead of sorting the entire log list.

---

## 3. Image Processing

Separate pixels into categories such as:

- Background
- Object
- Boundary

---

## 4. Data Classification

Group records into:

- Active
- Pending
- Archived

without performing a full sort.

---

## 5. Network Packet Processing

Categorize packets by priority:

- High
- Medium
- Low

using a single pass.

---

## 6. Memory Management

Partition memory blocks into:

- Free
- Reserved
- Allocated

efficiently.

---

## 7. Compiler Design

Partition tokens into categories such as:

- Keywords
- Identifiers
- Operators

before further processing.

---

# Pattern Recognition

Whenever you see:

- Three distinct categories
- Fixed number of values
- Need for in-place modification
- Requirement for O(n) time
- Constant extra space

consider using the **Dutch National Flag Algorithm**.

---

# Complexity Analysis

| Operation | Complexity |
|------------|------------|
| Time | **O(n)** |
| Space | **O(1)** |

---

# Complete Code

```python
class Solution:
    def sortZeroOneTwo(self, nums):
        low = 0
        mid = 0
        high = len(nums) - 1

        while mid <= high:

            if nums[mid] == 0:
                nums[low], nums[mid] = nums[mid], nums[low]
                low += 1
                mid += 1

            elif nums[mid] == 1:
                mid += 1

            else:
                nums[mid], nums[high] = nums[high], nums[mid]
                high -= 1
```

---

# Key Takeaways

- The Dutch National Flag Algorithm is a **partitioning technique**, not just a sorting algorithm.
- It is optimal for arrays with **three distinct categories**.
- It completes in **O(n)** time using **O(1)** extra space.
- The algorithm relies on maintaining **four well-defined regions** throughout execution.
- Understanding the **invariants** is more important than memorizing the code.
- As a software engineer, look for opportunities to **partition instead of sort** whenever the problem constraints allow it.
