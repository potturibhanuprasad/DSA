# Introduction to Singly Linked List

A **singly linked list** is a linear data structure where elements are **not stored in contiguous memory locations**. Instead, it forms a chain of independent elements called **nodes**, where each node contains **the actual data** and a **reference (pointer) to the next node**. The list begins at a designated node called the **head**, and the final node points to `None` or `null`, signaling the end of the sequence.

### Key Characteristics
* **Dynamic Size**: It grows or shrinks dynamically without requiring a fixed array size limit.
* **Efficient Insertions/Deletions**: Adding or removing elements does not require shifting items, yielding \(O(1)\) complexity at the head.
* **Sequential Access**: Direct index-based retrieval is impossible; accessing an element requires an \(O(n)\) linear traversal from the head.

---

### Complexity Analysis


| Operation | Time Complexity (Average/Worst) | Space Complexity | Reason |
| :--- | :--- | :--- | :--- |
| **Prepend** (Insert at Head) | \(O(1)\) | \(O(1)\) | Direct pointer reassignment at the head. |
| **Append** (Insert at Tail) | \(O(n)\) | \(O(1)\) | Requires traversing the whole list to find the last node. |
| **Deletion** (By Value) | \(O(n)\) | \(O(1)\) | Requires finding the target node and updating the previous pointer. |
| **Search / Access** | \(O(n)\) | \(O(1)\) | Requires sequential traversal from the head node. |

---

### Python Implementation

This production-ready Python code includes methods to prepend, append, and delete nodes by value.

```python
class Node:
    def __init__(self, data):
        self.data = data  
        self.next = None  

class SinglyLinkedList:
    def __init__(self):
        self.head = None  

    def prepend(self, data):
        """Insert a new node at the very beginning of the list."""
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node

    def append(self, data):
        """Insert a new node at the end of the list."""
        new_node = Node(data)
        if not self.head:
            self.head = new_node
            return
        
        current = self.head
        while current.next:
            current = current.next
        current.next = new_node

    def delete_by_value(self, key):
        """Delete the first occurrence of a node containing the specified key."""
        current = self.head

        # Case 1: The head node holds the key
        if current and current.data == key:
            self.head = current.next
            return

        # Case 2: Search for the key to delete
        prev = None
        while current and current.data != key:
            prev = current
            current = current.next

        # Case 3: Key was not found in the list
        if not current:
            return

        # Unlink the node from the linked list
        prev.next = current.next

    def display(self):
        """Print the complete linked list sequence."""
        current = self.head
        while current:
            print(current.data, end=" -> ")
            current = current.next
        print("None")


# Execution Wrapper
if __name__ == "__main__":
    sll = SinglyLinkedList()
    sll.prepend(20)
    sll.prepend(10)        # List: 10 -> 20 -> None
    sll.append(30)         # List: 10 -> 20 -> 30 -> None
    sll.display()          # Output: 10 -> 20 -> 30 -> None

    sll.delete_by_value(20)
    sll.display()          # Output: 10 -> 30 -> None
```

---

### Java Implementation

This complete Java implementation includes the identical prepend, append, and delete operations.

```java
class Node {
    int data;     
    Node next;    

    public Node(int data) {
        this.data = data;
        this.next = null;
    }
}

class SinglyLinkedList {
    Node head = null; 

    // Insert a new node at the very beginning of the list
    public void prepend(int data) {
        Node new_node = new Node(data);
        new_node.next = head;
        head = new_node;
    }

    // Insert a new node at the end of the list
    public void append(int data) {
        Node new_node = new Node(data);
        if (head == null) {
            head = new_node;
            return;
        }

        Node current = head;
        while (current.next != null) {
            current = current.next;
        }
        current.next = new_node;
    }

    // Delete the first occurrence of a node containing the specified key
    public void deleteByValue(int key) {
        Node current = head;

        // Case 1: The head node holds the key
        if (current != null && current.data == key) {
            head = current.next;
            return;
        }

        // Case 2: Search for the key to delete
        Node prev = null;
        while (current != null && current.data != key) {
            prev = current;
            current = current.next;
        }

        // Case 3: Key was not found in the list
        if (current == null) {
            return;
        }

        // Unlink the node from the linked list
        prev.next = current.next;
    }

    // Print the complete linked list sequence
    public void display() {
        Node current = head;
        while (current != null) {
            System.out.print(current.data + " -> ");
            current = current.next;
        }
        System.out.println("null");
    }

    // Execution Wrapper
    public static void main(String[] args) {
        SinglyLinkedList sll = new SinglyLinkedList();
        sll.prepend(20);
        sll.prepend(10);        // List: 10 -> 20 -> null
        sll.append(30);         // List: 10 -> 20 -> 30 -> null
        sll.display();          // Output: 10 -> 20 -> 30 -> null

        sll.deleteByValue(20);
        sll.display();          // Output: 10 -> 30 -> null
    }
}
```
