* An object is considered immutable if its state cannot change after it is constructed.
* Immutable objects are thread safe; they offer higher security than mutable objects.

To make a class immutable:
1. Don't provide setter methods;
2. Make all fields final and private;
3. Don't allow sub classes to override methods (declare class final or make constructor private and construct instances in factory methods).

Examples of immutable classes:
- STRING, Primitive Wrappers: INTEGER, LONG, SHORT, DOUBLE, FLOAT, CHARACTER, BYTE, BOOLEAN;