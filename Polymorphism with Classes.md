# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```
# Beans class
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")


# Mango class
class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")


# Generic function
def func(obj):
    obj.type()
    obj.color()


# Create objects
obj_beans = Beans()
obj_mango = Mango()

# Call generic function
func(obj_beans)
func(obj_mango)
```
## Output
<img width="810" height="180" alt="image" src="https://github.com/user-attachments/assets/7aa3405a-0a1e-4f26-83a0-5eb3ee21c0cb" />

## Result
Thus, the Python program to demonstrate polymorphism using the classes Beans and Mango with a generic function was executed successfully.
