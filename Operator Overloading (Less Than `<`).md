# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program

class Box:
    def __init__(self, weight):
        self.weight = weight

  def __lt__(self, other):
        if isinstance(other, Box):
            return self.weight < other.weight
        return NotImplemented

 def __str__(self):
        return f"Box(weight={self.weight})"


b1 = Box(12)
b2 = Box(20)

print(f"{b1} < {b2}: {b1 < b2}")
print(f"{b2} < {b1}: {b2 < b1}")
print("Sorted boxes:", [str(b) for b in sorted([b2, b1])])

## Output
Box(weight=12) < Box(weight=20): True

Box(weight=20) < Box(weight=12): False

Sorted boxes: ['Box(weight=12)', 'Box(weight=20)']

## Result

The program overloads the less-than operator via __lt__ so Box instances can be compared directly by weight (True for 12 < 20, False for 20 < 12) and sorted with sorted().
