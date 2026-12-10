# 🔤 Dictionary – Sort a Dictionary by Keys and Values in Python

## 🎯 Aim
To write a Python program that sorts a dictionary alphabetically by its keys and by its values.

## 🧠 Algorithm
1. Start the program.
2. Define a dictionary containing string keys and string values.
3. Sort the dictionary by keys using `sorted(dictionary.items())`.
4. Convert the sorted key-value pairs back into a dictionary using `dict()`.
5. Sort the dictionary by values using `sorted(dictionary.items(), key=lambda item: item[1])`.
6. Convert the sorted value pairs back into a dictionary.
7. Display the original dictionary and both sorted dictionaries.
8. Stop the program.

## 🧪 Program
```python
dictionary = {
    'c': 'cherry',
    'a': 'apple',
    'b': 'banana'
}

sorted_by_keys = dict(sorted(dictionary.items()))
sorted_by_values = dict(
    sorted(dictionary.items(), key=lambda item: item[1])
)

print("Original dictionary:", dictionary)
print("Dictionary sorted by keys:", sorted_by_keys)
print("Dictionary sorted by values:", sorted_by_values)
```

## 📤 Sample Output
```text
Original dictionary: {'c': 'cherry', 'a': 'apple', 'b': 'banana'}
Dictionary sorted by keys: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
Dictionary sorted by values: {'a': 'apple', 'b': 'banana', 'c': 'cherry'}
```

## ✅ Result
Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.
