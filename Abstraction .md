# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    def __init__(self, length=10, breadth=5):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    def __init__(self, radius=7):
        self.radius = radius

    def calculate_area(self):
        return math.pi * self.radius * self.radius

r = Rectangle()
c = Circle()

print("Area of Rectangle:", r.calculate_area())
print("Area of Circle:", round(c.calculate_area(), 2))
```

## Output
<img width="300" height="72" alt="image" src="https://github.com/user-attachments/assets/360eea3a-9ba2-4d88-a6c8-32a8e8d1956a" />


## Result
# **Python OOP: Abstract Class & Method Example**

## **🎯 AIM**

To create an abstract class named `Shape` with an abstract method `calculate_area()` and implement it in two subclasses: `Rectangle` and `Circle`.

## **🧠 ALGORITHM**

1. Import `ABC` and `abstractmethod` from the `abc` module.
2. Create an abstract class named `Shape`.
3. Define the abstract method `calculate_area()`.
4. Create a subclass `Rectangle` and calculate its area.
5. Create a subclass `Circle` and calculate its area.
6. Create objects for both classes and call their methods.

## **💻 Program**

```
from abc import ABC, abstractmethodimport mathclass Shape(ABC):    @abstractmethod    def calculate_area(self):        passclass Rectangle(Shape):    def __init__(self, length=10, breadth=5):        self.length = length        self.breadth = breadth    def calculate_area(self):        return self.length * self.breadthclass Circle(Shape):    def __init__(self, radius=7):        self.radius = radius    def calculate_area(self):        return math.pi * self.radius * self.radiusr = Rectangle()c = Circle()print("Area of Rectangle:", r.calculate_area())print("Area of Circle:", round(c.calculate_area(), 2))
```

## **🖥️ Output**

```
Area of Rectangle: 50
Area of Circle: 153.94
```

## **✅ Result**

Thus, the Python OOP program using an abstract class and abstract method was executed successfully by implementing the `calculate_area()` method in the `Rectangle` and `Circle` subclasses.
