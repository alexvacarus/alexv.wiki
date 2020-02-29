In object-oriented computer programming, **SOLID** is a mnemonic acronym for five design principles intended to make software designs more understandable, flexible and maintainable.

* **Single responsibility principle**
A class should only have one responsibility. Furthermore, it should only have one reason to change.
Benefits:
1. Testing – A class with one responsibility will have far fewer test cases
2. Lower coupling – Less functionality in a single class will have fewer dependencies
3. Organization – Smaller, well-organized classes are easier to search than monolithic ones

* **Open–closed principle**
Classes should be open for extension, but closed for modification.
In doing so, we stop ourselves from modifying existing code and causing potential new bugs

* **Liskov substitution principle**
"Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program." See also design by contract.

* **Interface segregation principle**
Many smaller interfaces are better than one general-purpose interface.
The implementing classes only need to be concerned about the methods that are of interest to them.

* **Dependency inversion principle**
One should "depend upon abstractions, not concretions."
Instead of high-level modules depending on low-level modules, both will depend on abstractions.