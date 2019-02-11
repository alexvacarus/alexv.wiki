This keyword can only be used with a variable. Not with methods or classes!

If a variable is not shared between multiple threads, you don’t need to use volatile keyword with that variable.

Every thread accessing a volatile field will read its current value before continuing, instead of (potentially) using a cached value.

The Java volatile keyword is used to mark a Java variable as "being stored in main memory". More precisely that means, that every read and write of a volatile variable will be read from the computer's main memory, and not from the CPU cache.

