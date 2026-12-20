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
class Rectangle:

  def __init__(self, length, breadth):
  
   self.__length = length
        
 self.__breadth = breadth
        
  def get_dimensions(self):
    
   return self.__length, self.__breadth

   def set_dimensions(self, length, breadth):
   
   if length > 0 and breadth > 0:
        
 self.__length = length
            
 self.__breadth = breadth
            
   else:
        
   print("Length and breadth must be positive numbers.")

   def area(self):
   
 return self.__length * self.__breadth

  def perimeter(self):
  
  return 2 * (self.__length + self.__breadth)


rect = Rectangle(8, 5)

print("Initial dimensions (length, breadth):", rect.get_dimensions())

print("Area:", rect.area())

print("Perimeter:", rect.perimeter())

rect.set_dimensions(12, 6)

print("Updated dimensions (length, breadth):", rect.get_dimensions())

print("Updated Area:", rect.area())

## Output

Initial dimensions (length, breadth): (8, 5)

Area: 40

Perimeter: 26

Updated dimensions (length, breadth): (12, 6)

Updated Area: 72

## Result
The program successfully implements encapsulation in Rectangle by using private variables (__length and __breadth) and controlled getter/setter methods (get_dimensions and set_dimensions) to safely read, validate, and update the dimensions while computing area (40 then 72) and perimeter (26).
