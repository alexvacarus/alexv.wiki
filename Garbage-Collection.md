## 1) Can you trigger garbage collection from code?

The System.gc() command can issue a request to the JVM to prioritize garbage collection, but the non-deterministic nature of the garbage collection algorithms means there is no guarantee on when the JVM will respond to such a request.

Common wisdom is to avoid the System.gc() command in code and find other ways to configure the JVM's Java garbage collection algorithms to achieve optimal memory management performance.

## 2) Why is garbage collection necessary in Java?

In many programming languages, such as C and C++, when an object is no longer needed by a program, the developer must take programmatic steps to reclaim any space the object was allocated in memory.

This approach can be incredibly efficient when implemented properly. However, history has shown that when this process is done poorly, memory leaks can occur and crash an application.

When the Java language was created, Sun engineers decided that developers should not be responsible for managing the memory used by the objects they create. Instead, a garbage collection routine would be part of the JVM; this routine identifies objects that are no longer in use and deletes them from memory.

## 3) When does a Java object become available for garbage collection?

An object becomes available for garbage collection when it is marked as null, goes out of scope or is no longer referenced by any non-null objects within an application. In simple terms, a Java object becomes available for garbage collection when it is no longer in use by the application.

## 4) What does mark-and-sweep mean?

You can break garbage collection in Java into two major stages. The first is the mark stage, where the JVM looks at every object in memory and identifies whether it is still needed or not. If the object is not needed, it is marked for garbage collection.

The sweep is the second stage, where the JVM performs the garbage collection and memory reclamation.

Garbage collection algorithms that employ this sequence of events are known as mark-and-sweep garbage collectors.

## 5) What is the drawback to garbage collection?

The primary drawback to garbage collection is that it freezes all active threads when the memory reclamation phase takes place.

A full garbage collection cycle will run for several seconds -- or potentially even several minutes. Furthermore, garbage collection routines can't be scheduled. Imagine you're running a high-volume trading program. Now imagine a garbage collection routine happening two minutes before the stock market closes. A stop-the-world event on the JVM at that moment in time would lead to a large number of unhappy application users.

## 6) What Happens When There Is Not Enough Heap Space to Accommodate Storage of New Objects?
If there is no memory space for creating a new object in Heap, Java Virtual Machine throws OutOfMemoryError or more specifically java.lang.OutOfMemoryError heap space.

