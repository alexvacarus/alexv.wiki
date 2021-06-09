* In very simple terms, a lambda expression is a function that we can reference and pass around as an object.

* Moreover, lambda expressions introduce functional style processing in Java, and facilitate the writing of compact and easy-to-read code.

* As a result, lambda expressions are a natural replacement for anonymous classes such as method arguments. One of their main uses is to define inline implementations of functional interfaces.

* A lambda expression consists of two parts, the parameter part and the expressions part separated by a forward arrow:

```Java 
params -> expressions
```
Any lambda expression has the following characteristics:
* **Optional type declaration** – when declaring the parameters on the left-hand side of the lambda, we don't need to declare their types as the compiler can infer them from their values. So int param -> … and param ->… are all valid
* ** Optional parentheses** – when only a single parameter is declared, we don't need to place it in parentheses. This means param -> … and (param) -> … are all valid, but when more than one parameter is declared, parentheses are required
* **Optional curly braces** – when the expressions part only has a single statement, there is no need for curly braces. This means that param – > statement and param – > {statement;} are all valid, but curly braces are required when there is more than one statement
* **Optional return statement** – when the expression returns a value and it is wrapped inside curly braces, then we don't need a return statement. That means (a, b) – > {return a+b;} and (a, b) – > {a+b;} are both valid
