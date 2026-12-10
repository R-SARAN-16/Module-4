# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an `IndexError` when trying to access an element outside the valid range of a list.

## 🧠 Algorithm
1. Start the program.
2. Define a list named `list1` with integer elements.
3. Use a `try` block to access an element at index 5.
4. If the index is outside the list range, Python raises an `IndexError`.
5. Catch the exception using an `except IndexError` block.
6. Display the message `You're out of list range`.
7. Stop the program.

## 🧾 Program
```python
list1 = [10, 20, 30, 40, 50]

try:
    print("Element:", list1[5])
except IndexError:
    print("You're out of list range")
```

## 📤 Output
```text
You're out of list range
```

## ✅ Result
Thus, the Python program to handle an IndexError using a try-except block was executed successfully.
