# Understanding `self` in Python (With Real Examples)

## Introduction

One of the first things every Python developer notices while learning Object-Oriented Programming (OOP) is the `self` parameter.

```python
class Student:
    def greet(self):
        print("Hello")
```

Many beginners ask:

- What is `self`?
- Why do we need it?
- Can we remove it?
- Is `self` a keyword?
- Why doesn't Python automatically know which object called the method?

This document answers all of these questions.

---

# What is `self`?

`self` is a reference to the **current object (instance)** that is calling the method.

Think of it as:

> **"The object that is currently executing this method."**

For example,

```python
class Student:
    def greet(self):
        print("Hello")
```

Create an object:

```python
s1 = Student()
```

Now call:

```python
s1.greet()
```

Output:

```text
Hello
```

Although we wrote:

```python
s1.greet()
```

Python internally converts it into:

```python
Student.greet(s1)
```

Notice that `s1` is automatically passed as the first argument.

Therefore,

```python
def greet(self):
```

is actually receiving

```python
self = s1
```

---

# Visual Representation

```
           Student Class
                 │
        ┌────────┴────────┐
        │                 │
      s1 Object        s2 Object
```

Calling

```python
s1.greet()
```

internally becomes

```python
Student.greet(s1)
```

Calling

```python
s2.greet()
```

internally becomes

```python
Student.greet(s2)
```

So `self` always points to the object that called the method.

---

# Why Do We Need `self`?

Suppose every student has a different name.

```python
class Student:

    def __init__(self, name):
        self.name = name

    def greet(self):
        print("Hello", self.name)
```

Create two objects:

```python
s1 = Student("Alice")
s2 = Student("Bob")
```

Now,

```python
s1.greet()
```

Output

```text
Hello Alice
```

And,

```python
s2.greet()
```

Output

```text
Hello Bob
```

How did Python know which name to print?

Because

```python
self
```

points to the current object.

When

```python
s1.greet()
```

Python does

```python
Student.greet(s1)
```

When

```python
s2.greet()
```

Python does

```python
Student.greet(s2)
```

---

# Memory Representation

```
s1
+------------------+
| name = "Alice"   |
+------------------+

s2
+------------------+
| name = "Bob"     |
+------------------+
```

When `self.name` is used,

Python automatically accesses the correct object's memory.

---

# Real Example (Reverse Number)

Let's understand `self` using the following example.

```python
class Solution:
    # Function to reverse digits of a number
    def reverseNumber(self, n):

        revNum = 0

        while n > 0:

            lastDigit = n % 10

            revNum = revNum * 10 + lastDigit

            n = n // 10

        return revNum


obj = Solution()

num = 12345

print(obj.reverseNumber(num))
```

Output

```text
54321
```

---

# What Happens Internally?

When we write

```python
obj = Solution()

obj.reverseNumber(12345)
```

Python secretly converts it into

```python
Solution.reverseNumber(obj, 12345)
```

Notice carefully.

The method definition is

```python
def reverseNumber(self, n):
```

Python automatically assigns

```python
self = obj
n = 12345
```

So internally the function receives

```python
reverseNumber(obj, 12345)
```

This is why the first parameter must exist.

---

# Visual Representation

```
obj
 │
 ▼
+-------------------+
|  Solution Object  |
+-------------------+
```

When

```python
obj.reverseNumber(12345)
```

is executed,

Python sends

```
self ─────────► obj
n    ─────────► 12345
```

---

# Can We Remove `self`?

Suppose we write

```python
class Solution:

    def reverseNumber(n):

        return n
```

Now,

```python
obj = Solution()

obj.reverseNumber(10)
```

Python internally executes

```python
Solution.reverseNumber(obj, 10)
```

But the function accepts only one parameter.

Python now sees

```
reverseNumber(obj, 10)
```

which means

- obj
- 10

Two arguments are being passed.

Therefore Python raises

```text
TypeError:
reverseNumber() takes 1 positional argument but 2 were given
```

---

# Is `self` a Keyword?

No.

This works perfectly.

```python
class Student:

    def greet(me):
        print(me)
```

or

```python
class Student:

    def greet(this):
        print(this)
```

Both programs run correctly.

Python only requires that the **first parameter receives the object**.

However,

using anything other than `self` is strongly discouraged because every Python developer expects to see `self`.

---

# Why Is `self` Needed?

Without `self`, the method has no idea

- which object called it
- which object's variables should be accessed
- which object's data should be modified

`self` tells Python

> "Use the current object's data."

---

# Can We Call the Method Without an Object?

Yes.

Since

```python
obj.reverseNumber(12345)
```

becomes

```python
Solution.reverseNumber(obj, 12345)
```

you can directly call

```python
obj = Solution()

print(Solution.reverseNumber(obj, 12345))
```

Output

```text
54321
```

This proves that

> **`self` is simply the object passed as the first argument.**

---

# Common Interview Questions

## Q1. Is `self` a keyword?

**Answer**

No.

It is only a naming convention.

---

## Q2. Can we rename `self`?

Yes.

Example:

```python
class Demo:

    def show(this):
        print(this)
```

Works perfectly.

---

## Q3. Why doesn't Python automatically know the object?

It actually does.

Whenever you write

```python
obj.method()
```

Python automatically converts it into

```python
Class.method(obj)
```

The object is already known.

The first parameter (`self`) simply receives it.

---

## Q4. Why do we write `self.name`?

Because `name` belongs to an object.

Without `self`,

Python doesn't know which object's `name` should be accessed.

---

# Key Takeaways

- `self` refers to the current object.
- `self` is **not** a keyword.
- Python automatically passes the current object as the first argument.
- `obj.method()` is internally converted into `Class.method(obj)`.
- Without `self`, instance methods cannot access object variables.
- Every instance method should use `self` as its first parameter (by convention).

---

# Final Mental Model

Whenever you see

```python
obj.reverseNumber(12345)
```

Immediately think

```python
Solution.reverseNumber(obj, 12345)
```

Once this single concept becomes clear, `self` will never be confusing again.
