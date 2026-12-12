# 2. Python OOP: Encapsulation with Private Members
## NAME: S.YOGAVARSHINI
## REF NO: 26017818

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
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

rect = Rectangle(10, 5)
```
## Output
<img width="381" height="305" alt="image" src="https://github.com/user-attachments/assets/b4f84a8d-7c00-4b55-bf38-96e6db2444e0" />

## Result
Successfully implemented Encapsulation in Python by defining a class Rectangle with private member variables __length and __breadth.
