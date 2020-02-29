> Procedural programming is about writing procedures or methods that perform operations on the data, while object-oriented programming is about creating objects that contain both data and methods.

Object-oriented programming has several advantages over procedural programming:
* OOP is faster and easier to execute
* OOP provides a clear structure for the programs
* OOP helps to keep the Java code DRY "Don't Repeat Yourself", and makes the code easier to maintain, modify and debug
* OOP makes it possible to create full reusable applications with less code and shorter development time

***

## Abstraction
* Data abstraction is the process of hiding certain details and showing only essential information to the user.
* Abstraction can be achieved with either abstract classes or interfaces
* See _abstract_ keyword (abstract classes and methods)

***

## Encapsulation
The meaning of Encapsulation, is to make sure that "sensitive" data is hidden from users. To achieve this, you must:
* declare class variables/attributes as private
* provide public get and set methods to access and update the value of a private variable

***

## Inheritance
* In Java, it is possible to inherit attributes and methods from one class to another.
* Inheritance is the mechanism by which an object acquires the some/all properties of another object.
* To inherit from a class, use the extends keyword.
* **It is useful for code reusability: reuse attributes and methods of an existing class when you create a new class.**

***

## Polymorphism
* Polymorphism means "many forms", and it occurs when we have many classes that are related to each other by inheritance.
* Polymorphism means to process objects differently based on their data type.
* Inheritance lets us inherit attributes and methods from another class. Polymorphism uses those methods to perform different tasks. This allows us to perform a single action in different ways.

For example, think of a superclass called Animal that has a method called animalSound(). Subclasses of Animals could be Pigs, Cats, Dogs, Birds - And they also have their own implementation of an animal sound (the pig oinks, and the cat meows, etc.):
