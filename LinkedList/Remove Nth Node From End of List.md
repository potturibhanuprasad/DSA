# LeetCode 19: Remove Nth Node From End of List

## Problem Statement
Given the `head` of a singly linked list, remove the `n`-th node from the end of the list and return its head.

* **Constraints:** Solve it in \(O(1)\) extra space complexity.
* Could you do this in one pass?

---

## The Role of the Dummy Node

### Why do we need a Dummy Node?
To delete any node in a singly linked list, your pointer **must stop at the node immediately before the target node**. If your pointer is sitting directly on the target node, you cannot change the preceding node's `next` reference. 

A dummy node acts as a fake head node placed at index `-1`. It provides a safe structural anchor so that the `slow` pointer can stop *before* the real head node if the head node itself needs to be removed.

### Critical Edge Cases That Fail Without a Dummy Node

#### Case 1: Removing the Head Node (List Length == n)
* **Example:** `List = [1 -> 2]`, `n = 2` (Remove the 1st node from the end, which is `1`).
* **Failure without Dummy:** The `fast` pointer moves `n` steps forward and lands on `Null`. Since `fast` is already `Null`, the `while fast:` loop never runs. The `slow` pointer stays stuck exactly on the head node (`1`). Executing `slow.next = slow.next.next` deletes node `2` instead of node `1`!
* **Success with Dummy:** Placing a dummy node before `1` allows `slow` to stay on the dummy node. When you run `slow.next = slow.next.next`, it cleanly unlinks the head node (`1`) and hooks up directly to `2`.

#### Case 2: Single Node List
* **Example:** `List = [1]`, `n = 1` (Remove the only node).
* **Failure without Dummy:** Both `fast` and `slow` start at `1`. Moving `fast` forward by `n` steps sends it to `Null`. The `while` loop is skipped. `slow` is sitting on `1`, and trying to execute `slow.next.next` triggers a **NullPointerException** (or `AttributeError` in Python) because `slow.next` is already `Null`.
* **Success with Dummy:** `slow` safely stops on the dummy node. It rewrites `dummy.next` to `Null`, completely removing the single node list without throwing errors.

---

## Visual Walkthrough Example

### Input List
```text
List:    [ Head ]
         (Val: 1) -> (Val: 2) -> (Val: 3) -> (Val: 4) -> (Val: 5) -> Null
n = 2    (We need to remove the 2nd node from the end, which is node 4)
```

### Step-by-Step Transformation (Two-Pointer One-Pass)
1. **Initialization**: Create a `dummy` node pointing to `head`. Place both `fast` and `slow` at `dummy`.
```text
[ Dummy ] -> (Val: 1) -> (Val: 2) -> (Val: 3) -> (Val: 4) -> (Val: 5) -> Null
  ^   ^
slow fast
```

2. **Advance Fast Pointer**: Move `fast` ahead by `n + 1` steps (3 steps).
```text
[ Dummy ] -> (Val: 1) -> (Val: 2) -> (Val: 3) -> (Val: 4) -> (Val: 5) -> Null
  ^                                    ^
 slow                                 fast
```

3. **Slide Together**: Move both `fast` and `slow` until `fast` reaches `Null`.
```text
[ Dummy ] -> (Val: 1) -> (Val: 2) -> (Val: 3) -> (Val: 4) -> (Val: 5) -> Null
                                       ^                                    ^
                                      slow                                 fast
```

4. **Deletion**: Update `slow.next` to skip the target node (`slow.next = slow.next.next`).
```text
                 +-------------------------------+
                 |                               v
(Val: 2) -> (Val: 3)    (Val: 4) [Deleted]    (Val: 5) -> Null
```

### Final Output List
```text
Nodes:   (Val: 1) -> (Val: 2) -> (Val: 3) -> (Val: 5) -> Null
```

---

## 1. Brute Force Approach (Two-Pass Length Counting)

### Concept
We traverse the list completely in the first pass to count its total length. In the second pass, we locate the node right before the target node using the math formula `target_index = length - n`. We then modify its pointer to skip the deleted node.

* **Time Complexity:** \(O(L)\) — Requires two full passes through the list (where \(L\) is list length).
* **Space Complexity:** \(O(1)\) — Only uses static reference variables.

### Python Code (Two-Pass)
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        length = 0
        curr = head

        # Step 1: Find total length of the list
        while curr:
            length += 1
            curr = curr.next

        # Edge Case: If we need to remove the head node itself
        if length == n:
            return head.next

        # Step 2: Find the node right before the one to delete
        target = length - n
        curr = head

        for _ in range(target - 1):
            curr = curr.next

        # Step 3: Unlink the target node
        curr.next = curr.next.next

        return head
```

### Java Code (Two-Pass)
```java
class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}

class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        int length = 0;
        ListNode curr = head;

        // Step 1: Find total length of the list
        while (curr != null) {
            length++;
            curr = curr.next;
        }

        // Edge Case: If we need to remove the head node itself
        if (length == n) {
            return head.next;
        }

        // Step 2: Find the node right before the one to delete
        int target = length - n;
        curr = head;

        for (int i = 0; i < target - 1; i++) {
            curr = curr.next;
        }

        // Step 3: Unlink the target node
        curr.next = curr.next.next;

        return head;
    }
}
```

---

## 2. Optimized Approach (Two-Pointer One-Pass)

### Concept
We use a **dummy node** to handle edge cases easily (like deleting a single-node list or removing the head node). By maintaining a fixed delay gap of `n` nodes between the `fast` and `slow` pointer, the `slow` pointer settles perfectly onto the node **right before** the target node when `fast` reaches the end.

* **Time Complexity:** \(O(L)\) — Single pass traversal.
* **Space Complexity:** \(O(1)\) — No extra data allocations.

### Python Code (Optimized One-Pass)
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        # Dummy node simplifies edge cases like removing the head node
        dummy = ListNode(0, head)
        fast = slow = dummy

        # Advance fast pointer so that there is a gap of n nodes between fast and slow
        for _ in range(n + 1):
            fast = fast.next

        # Move both pointers simultaneously until fast reaches the end
        while fast:
            fast = fast.next
            slow = slow.next

        # Skip the target node
        slow.next = slow.next.next

        return dummy.next
```

### Java Code (Optimized One-Pass)
```java
class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}

class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        // Dummy node simplifies edge cases like removing the head node
        ListNode dummy = new ListNode(0, head);
        ListNode fast = dummy;
        ListNode slow = dummy;

        // Advance fast pointer so that there is a gap of n nodes between fast and slow
        for (int i = 0; i <= n; i++) {
            fast = fast.next;
        }

        // Move both pointers simultaneously until fast reaches the end
        while (fast != null) {
            fast = fast.next;
            slow = slow.next;
        }

        // Skip the target node
        slow.next = slow.next.next;

        return dummy.next;
    }
}
```
