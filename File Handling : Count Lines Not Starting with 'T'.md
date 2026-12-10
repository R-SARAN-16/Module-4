# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in `story.txt` that do not start with the uppercase letter `T`.

## 🧠 Algorithm
1. Start the program.
2. Create a text file named `story.txt` in the same folder as the Python program, using the sample content shown below.
3. Open `story.txt` in read mode using a `with` statement.
4. Initialize a counter named `count` to zero.
5. Read the file one line at a time.
6. Remove leading whitespace from each line using `lstrip()`.
7. If the line is not empty and does not start with `T`, increment the counter.
8. Display the final count.
9. Stop the program.

## 📄 Sample File: story.txt
Create a file named `story.txt` in the same folder and enter:
```text
The sun was shining.
A bird was singing.
Trees moved in the wind.
Today was a happy day.
It was a peaceful morning.
```

## 🧾 Program
```python
count = 0

with open("story.txt", "r") as file:
    for line in file:
        line = line.lstrip()
        if line and not line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```

## 📤 Sample Output
```text
Number of lines not starting with 'T': 2
```

## ✅ Result
Thus, the Python program to count the lines in story.txt that do not start with the uppercase letter 'T' was executed successfully.
