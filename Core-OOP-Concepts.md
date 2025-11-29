# Core OOP Concepts

## Classes and Objects
A class is a blueprint. An object is an instance created from that blueprint.

### Example (C++)
class Player {
public:
    int health;
};

Player p1;

---

## Instance Variables
Variables that belong to an object, not the class itself.

## Member Variables
Same idea as instance variables – variables inside a class.

## Class Variables (Static Variables)
Shared across all objects of the same class.

### Example:
class Counter {
public:
    static int count;
};

## Methods
Functions inside a class.

## Static Methods
Can be called without creating an object.

## Constructors
Special method that runs when an object is created.

## Destructors
Runs when an object is destroyed (C++ automatic memory cleanup).

---

## Encapsulation
Keeping data safe by restricting access.

### Example:
private variables + public getters/setters.

---

## Inheritance
One class gets features from another.

## Polymorphism
One function can have different forms.

### Example:
- Overloading (same name, different parameters)
- Overriding (child changes parent method)

## Method Overloading
Same method name, different parameters.

## Operator Overloading (C++ only)
Changing how operators work for class types.

---

## Multiple Inheritance (C++)
A class inherits from more than one parent.

## Abstract Classes
Classes that cannot be instantiated.  
Contain at least one pure virtual method.

## Interfaces
Like abstract classes but only method definitions.

## Virtual Functions (Dynamic Dispatch)
Lets C++ choose the correct overridden function at runtime.
