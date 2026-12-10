# Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges two dictionaries using the dictionary unpacking operator (`**`).

## 🧠 Algorithm
1. Start the program.
2. Define two dictionaries named `dict1` and `dict2`.
3. Define a function named `merge()` that accepts both dictionaries.
4. Merge the dictionaries using `{**dict1, **dict2}`.
5. If a key occurs in both dictionaries, the value from the second dictionary replaces the first.
6. Display the merged dictionary.
7. Stop the program.

## 🧾 Program
```python
def merge(dict1, dict2):
    return {**dict1, **dict2}

dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'c': 4, 'd': 5, 'e': 6}

merged_dict = merge(dict1, dict2)

print("First dictionary:", dict1)
print("Second dictionary:", dict2)
print("Merged dictionary:", merged_dict)
```

## 📤 Sample Output
```text
First dictionary: {'a': 1, 'b': 2, 'c': 3}
Second dictionary: {'c': 4, 'd': 5, 'e': 6}
Merged dictionary: {'a': 1, 'b': 2, 'c': 4, 'd': 5, 'e': 6}
```

## ✅ Result
Thus, the Python program to merge two dictionaries using the dictionary unpacking operator was executed successfully.
