# LeetCode 328: Odd Even Linked List

## Problem Statement
Given the `head` of a singly linked list, group all the nodes with odd indices together followed by the nodes with even indices, and return the reordered list. 

* The **first** node is considered odd, the **second** node even, and so on.
* The relative order inside both the even and odd groups should remain as it was in the input.
* **Constraints:** Solve it in \(O(1)\) extra space complexity and \(O(n)\) time complexity.

---

## Visual Walkthrough Example

### Input List
```text
Index:    1 (Odd)      2 (Even)     3 (Odd)      4 (Even)     5 (Odd)
Nodes:   [ Head ]
         (Val: 1)  ->  (Val: 2) ->  (Val: 3)  -> (Val: 4)  -> (Val: 5) -> Null
```

### Step-by-Step Transformation (Optimized In-Place)
1. **Initialization**: `odd` points to node 1, `even` and `evenHead` point to node 2.
2. **Loop 1**: 
   * `odd.next` becomes node 3. Move `odd` to node 3.
   * `even.next` becomes node 4. Move `even` to node 4.
3. **Loop 2**: 
   * `odd.next` becomes node 5. Move `odd` to node 5.
   * `even.next` becomes `Null`. Move `even` to `Null`.
4. **Loop Terminated**: `even` is now `Null`.
5. **Connection**: Connect the end of the odd list (`odd.next`) to the start of the even list (`evenHead`).

### Final Output List
```text
Nodes:   (Val: 1) -> (Val: 3) -> (Val: 5) -> (Val: 2) -> (Val: 4) -> Null
```

---

## 1. Brute Force Approach

### Concept
The simplest way to solve this is by using extra memory. We traverse the list and extract the data values into two separate arrays or array lists: one for odd-indexed elements and one for even-indexed elements. Then, we overwrite the data values of the original nodes in the linked list sequentially.

* **Time Complexity:** \(O(n)\) — Two passes over the list.
* **Space Complexity:** \(O(n)\) — Requires extra arrays to hold data.

### Python Code (Brute Force)
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def oddEvenList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head
        
        odds = []
        evens = []
        current = head
        is_odd = True
        
        # Step 1: Collect node values based on index alternatingly
        while current:
            if is_odd:
                odds.append(current.val)
            else:
                evens.append(current.val)
            is_odd = not is_odd
            current = current.next
            
        # Step 2: Write values back to the list
        combined = odds + evens
        current = head
        for val in combined:
            current.val = val
            current = current.next
            
        return head
```

### Java Code (Brute Force)
```java
import java.util.ArrayList;
import java.util.List;

class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}

class Solution {
    public ListNode oddEvenList(ListNode head) {
        if (head == null || head.next == null) {
            return head;
        }
        
        List<Integer> odds = new ArrayList<>();
        List<Integer> evens = new ArrayList<>();
        ListNode current = head;
        boolean isOdd = true;
        
        // Step 1: Collect values
        while (current != null) {
            if (isOdd) {
                odds.add(current.val);
            } else {
                evens.add(current.val);
            }
            isOdd = !isOdd;
            current = current.next;
        }
        
        // Step 2: Write back collected values
        current = head;
        for (int val : odds) {
            current.val = val;
            current = current.next;
        }
        for (int val : evens) {
            current.val = val;
            current = current.next;
        }
        
        return head;
    }
}
```

---

## 2. Optimized Approach (In-Place Pointer Manipulation)

### Concept
This is the logic you implemented today! Instead of allocating new lists, we split the existing list into two independent chains by manipulating the `next` pointers. We use an `odd` pointer, an `even` pointer, and keep a fixed reference to `evenHead` so we can splice them together at the end.

* **Time Complexity:** \(O(n)\) — Single pass traversal.
* **Space Complexity:** \(O(1)\) — Only a few reference pointers used.

### Python Code (Optimized)
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def oddEvenList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # Edge case check for empty list or single item list
        if head == None or head.next == None:
            return head
        
        odd = head
        even = head.next
        evenHead = head.next  # Preserve the start of the even list
        
        while even != None and even.next != None:
            odd.next = odd.next.next    # Skip even node, link to next odd
            even.next = even.next.next  # Skip odd node, link to next even
            odd = odd.next              # Advance odd pointer
            even = even.next            # Advance even pointer
            
        odd.next = evenHead  # Connect odd list tail to even list head
        return head
```

### Java Code (Optimized)
```java
class ListNode {
    int val;
    ListNode next;
    ListNode() {}
    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }
}

class Solution {
    public ListNode oddEvenList(ListNode head) {
        // Edge case check for empty list or single item list
        if (head == null || head.next == null) {
            return head;
        }
        
        ListNode odd = head;
        ListNode even = head.next;
        ListNode evenHead = head.next; // Preserve the start of the even list
        
        while (even != null && even.next != null) {
            odd.next = odd.next.next;    // Skip even node, link to next odd
            even.next = even.next.next;  // Skip odd node, link to next even
            odd = odd.next;              // Advance odd pointer
            even = even.next;            // Advance even pointer
        }
        
        odd.next = evenHead; // Connect odd list tail to even list head
        return head;
    }
}
```
