# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```

class Rectangle:

    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display(self):
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

# Create an object
r = Rectangle(10, 5)

# Display values
r.display()

```
## Output

<img width="1536" height="644" alt="{A884CB69-7901-4B34-89B3-B7C54901A61C}" src="https://github.com/user-attachments/assets/894c0412-1063-4dd2-866f-c08b2d5bac97" />

## Result
Thus, Encapsulation in Python was implemented successfully using private member variables __length and __breadth in the Rectangle class.
