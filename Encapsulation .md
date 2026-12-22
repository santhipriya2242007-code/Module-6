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

r = Rectangle(10, 5)
r.display()
```

## Output
<img width="185" height="77" alt="image" src="https://github.com/user-attachments/assets/badeb07a-57a7-4abe-b43f-3259dec7f4d0" />


## Result
# **Python OOP: Encapsulation with Private Members**

## **🎯 AIM**

To implement Encapsulation in Python by defining a class `Rectangle` with private member variables `__length` and `__breadth`.

## **🧠 ALGORITHM**

1. Create a class named `Rectangle`.
2. Declare two private variables `__length` and `__breadth`.
3. Use the `__init__()` constructor to initialize the variables.
4. Display the private variables inside the class.
5. Create an object of the `Rectangle` class.

## **💻 Program**

```
class Rectangle:    def __init__(self, length, breadth):        self.__length = length        self.__breadth = breadth    def display(self):        print("Length:", self.__length)        print("Breadth:", self.__breadth)r = Rectangle(10, 5)r.display()
```

## **🖥️ Output**

```
Length: 10
Breadth: 5
```

## **✅ Result**

Thus, the Python program to implement Encapsulation using private member variables was executed successfully.
