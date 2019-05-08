### Why does a static block have no name?
It doesn't have a name because there is no need to refer it from within the source code.
Static blocks are loaded and executed when the class is initialized, they cannot be called by other methods so they don't need a name.

***

### What is the difference between singleton design pattern and static class?
**Static** is used in context of a field in a class. For example a class can have a static field or any static method.

**Singleton** is a class that can be instantiated only one time in a JVM per class loader.


**The big difference between singleton and a bunch of static methods is that singletons can implement interfaces (or derive from useful base classes.**

**STATIC CLASS** is an approach to make the class singleton by declaring all methods as static so that you can't create any instance of that class and can call the static method directly.

Other differences:
* Singleton objects are stored in heap, Static objects are stored in stack;
* We can clone the Singleton object, but we can not clone the Static class object;
* Singleton class follows the OOP (object oriented principles) but not Static class;

***

* We cannot override a static method because in overriding the methods are resolved at runtime whereas static methods are resolved at compile time.

***

** Things you can mark as static: **
* Methods
* Variables
* A class nested within another class, but not within a method
* Initialization blocks

** Things you can’t mark as static: **
* Constructors (makes no sense; a constructor is used only to create instances)
* Classes (unless they are nested)
* Interfaces (unless they are nested)
* Method local inner classes (not on the OCA 8 exam)
* Inner class methods and instance variables (not on the OCA 8 exam)
* Local variables