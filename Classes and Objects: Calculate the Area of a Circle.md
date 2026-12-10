# Classes and Objects in Python: Calculate the Area of a Circle

## 🎯 Aim
To write a Python program that calculates the area of a circle using a class named `cse` and a method named `mech`.

## 🧠 Algorithm
1. Start the program.
2. Import the `math` module to use the value of pi.
3. Define a class named `cse`.
4. Define a method `mech` that accepts the radius and calculates the area using the formula: Area = pi × radius × radius.
5. Read the radius from the user.
6. Create an object of the class and call the `mech` method.
7. Display the calculated area.
8. Stop the program.

## 🧾 Program
```python
import math

class cse:
    def mech(self, radius):
        area = math.pi * radius ** 2
        print("Area of the circle:", area)

radius = float(input("Enter the radius of the circle: "))

if radius < 0:
    print("Radius cannot be negative.")
else:
    obj = cse()
    obj.mech(radius)
```

## 📤 Sample Output
```text
Enter the radius of the circle: 5
Area of the circle: 78.53981633974483
```

## ✅ Result
Thus, the Python program to calculate the area of a circle using a class and object was executed successfully.
