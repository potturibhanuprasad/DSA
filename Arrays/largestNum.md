# Find the Largest Element in an Array

## Problem Statement
Given an array, we have to find the largest element in the array.

---

## Examples

### Example 1
* **Input:** `arr[] = {2, 5, 1, 3, 0}`
* **Output:** `5`
* **Explanation:** 5 is the largest element in the array.

### Example 2
* **Input:** `arr[] = {8, 10, 5, 7, 9}`
* **Output:** `10`
* **Explanation:** 10 is the largest element in the array.

---

## Approach 1: Brute Force

### Algorithm
1. Sort the array in ascending order.
2. Print the element at the `(size of the array - 1)th` index, which corresponds to the largest element in the array.

### Code (Python)
```python
# Function to sort the array and return the largest element
def sortArr(arr):
    # Sort the array in ascending order
    arr.sort()
    
    # Return the last element (largest element) after sorting
    return arr[-1]

# Driver code
if __name__ == "__main__":
    # Initialize arrays
    arr1 = [2, 5, 1, 3, 0]
    arr2 = [8, 10, 5, 7, 9]
    
    # Find and output the largest element in both arrays
    print("The Largest element in the array is:", sortArr(arr1))
    print("The Largest element in the array is:", sortArr(arr2))
```

### Complexity Analysis
* **Time Complexity:** O(N log N), where N is the size of the array, as we are sorting the array.
* **Space Complexity:** O(1), as we are using a constant amount of extra space.

---

## Approach 2: Optimal Approach

### Algorithm
1. Create a variable called `max` and initialize it with the value of the first element in the array.
2. Use a `for` loop to iterate through the rest of the elements in the array.
3. In each iteration, compare the current element with the `max` variable.
4. If the current element is greater than the `max` value, update the `max` value with the current element's value.
5. After completing the loop, return the `max` variable, which will hold the largest value in the array.

### Code (Python)
```python
# Function to find the largest element in the array
def findLargestElement(arr, n):
    max = arr[0]  # Initialize max with the first element in the array

    # Iterate through the array to find the maximum element
    for i in range(1, n):
        if arr[i] > max:  # If the current element is greater than max, update max
            max = arr[i]

    return max  # Return the largest element found

# Driver code
if __name__ == "__main__":
    # Array 1
    arr1 = [2, 5, 1, 3, 0]
    n = len(arr1)  # Size of the array
    max = findLargestElement(arr1, n)  # Call the function to find the largest element
    print("The largest element in the array is:", max)  # Output the result

    # Array 2
    arr2 = [8, 10, 5, 7, 9]
    n = len(arr2)  # Size of the array
    max = findLargestElement(arr2, n)  # Call the function to find the largest element
    print("The largest element in the array is:", max)  # Output the result
```

### Complexity Analysis
* **Time Complexity:** O(N), where N is the size of the array, as we are iterating through the array exactly once.
* **Space Complexity:** O(1), as we are using a constant amount of extra space.
