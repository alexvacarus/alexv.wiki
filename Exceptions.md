**SHORT VERSION**

**1) Checked Exception**
The classes which directly inherit Throwable class except RuntimeException and Error are known as checked exceptions e.g. IOException, SQLException etc. Checked exceptions are checked at compile-time.

**2) Unchecked Exception**
The classes which inherit RuntimeException are known as unchecked exceptions e.g. ArithmeticException, NullPointerException, ArrayIndexOutOfBoundsException etc. Unchecked exceptions are not checked at compile-time, but they are checked at runtime.

**3) Error**
Error is irrecoverable e.g. OutOfMemoryError, VirtualMachineError, AssertionError etc.


***
**LONG VERSION**

An **exception** is an event, which occurs during the execution of a program, that disrupts the normal flow of the program's instructions.
Creating an exception object and handing it to the runtime system is called **throwing an exception**.

## The Three Kinds of Exceptions
**_Checked exceptions_** are subject to the Catch or Specify Requirement. All exceptions are checked exceptions, except for those indicated by Error, RuntimeException, and their subclasses.

**_Error_** - these are exceptional conditions that are external to the application, and that the application usually cannot anticipate or recover from. For example, suppose that an application successfully opens a file for input, but is unable to read the file because of a hardware or system malfunction. The unsuccessful read will throw java.io.IOError.
Errors are not subject to the Catch or Specify Requirement. Errors are those exceptions indicated by _Error_ and its subclasses.

**_Runtime exception_** - these are exceptional conditions that are internal to the application, and that the application usually cannot anticipate or recover from.
Runtime exceptions are not subject to the Catch or Specify Requirement. Runtime exceptions are those indicated by RuntimeException and its subclasses.

**Errors and runtime exceptions are collectively known as unchecked exceptions.**

![](https://static.javatpoint.com/images/throwable.png)