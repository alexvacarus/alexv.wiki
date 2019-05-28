
```java
class Singleton{
    public String str;
    private static Singleton singletonInstance;
    private Singleton(){}
    
    static Singleton getSingleInstance(){
        if(singletonInstance==null) {
            singletonInstance = new Singleton();
        }
        return singletonInstance;
    }
}
```

The singleton pattern is a design pattern that restricts the instantiation of a class to one object. This is useful when exactly one object is needed to coordinate actions across the system.

Critics consider the singleton to be an anti-pattern in that it is frequently used in scenarios where it is not beneficial, introduces unnecessary restrictions in situations where a sole instance of a class is not actually required, and introduces global state into an application.

An implementation of the singleton pattern must:
* ensure that only one instance of the singleton class ever exists; 
* and provide global access to that instance.

Typically, this is done by:
* declaring all constructors of the class to be private; 
* and providing a static method that returns a reference to the instance.


### USES OF SINGLETON DESIGN PATTERN

**Logger** : 
Singleton is a good potential candidate for using in the log files generation. Imagine an application where the logging utility has to produce one log file based on the messages received from the users. If there is multiple client application using this logging utility class they might create multiple instances of this class and it can potentially cause issues during concurrent access to the same logger file. We can use the logger utility class as a singleton and provide a global point of reference.

**Configuration File**: 
This is another potential candidate for Singleton pattern because this has a performance benefit as it prevents multiple users to repeatedly access and read the configuration file or properties file. It creates a single instance of the configuration file which can be accessed by multiple calls concurrently as it will provide static config data loaded into in-memory objects. The application only reads from the configuration file at the first time and there after from second call onwards the client applications read the data from in-memory objects.


**Question: Why can’t we use a static class instead of singleton?**

**Answer:**
* One of the key advantages of singleton over static class is that it can implement interfaces and extend classes while the static class cannot (it can extend classes, but it does not inherit their instance members). 
* If we consider a static class it can only be a nested static class as top level class cannot be a static class. Static means that it belongs to a class it is in and not to any instance. So it cannot be a top level class.
* Another difference is that static class will have all its member as static only unlike Singleton.
* Another advantage of Singleton is that it can be lazily loaded whereas static will be initialized whenever it is first loaded.
* **Singleton object stores in Heap but, static object stores in stack.**
* We can clone the object of Singleton but, we can not clone the static class object.
* Singleton can use the Object Oriented feature of polymorphism but static class cannot.

