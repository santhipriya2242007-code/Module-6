# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:

```
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish = Fish()
obj_hammerhead = Shark()

for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```
## OUTPUT
<img width="115" height="71" alt="image" src="https://github.com/user-attachments/assets/bb697704-036f-4177-b985-866fc4b14666" />

## RESULT
# **Method Overriding – Fish and Shark Class Inheritance in Python**

## **🧠 AIM**

To write a Python program that demonstrates inheritance by creating a parent class `Fish` and a child class `Shark` that overrides the `type()` method.

## **📋 ALGORITHM**

1. Create a parent class named `Fish`.
2. Define a method `type()` to print `"fish"`.
3. Create a child class named `Shark` inheriting from `Fish`.
4. Override the `type()` method to print `"shark"`.
5. Create objects for both classes.
6. Use a `for` loop to call the `type()` method.
7. Display the output.

## **💻 PROGRAM**

```
class Fish:    def type(self):        print("fish")class Shark(Fish):    def type(self):        print("shark")obj_goldfish = Fish()obj_hammerhead = Shark()for obj in (obj_goldfish, obj_hammerhead):    obj.type()
```

## **🖥️ OUTPUT**

```
fish
shark
```

## **✅ RESULT**

Thus, the Python program to demonstrate method overriding using Fish and Shark class inheritance was executed successfully.
