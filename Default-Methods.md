* A default method is a method with an implementation, which can be found in an interface.

* We can use a default method to add a new functionality to an interface, while maintaining backward compatibility with classes that are already implementing the interface:
``` Java
public interface Vehicle {
    public void move();
    default void hoot() {
        System.out.println("peep!");
    }
}
```
* Usually when we add a new abstract method to an interface, all implementing classes will break until they implement the new abstract method. In Java 8, this problem was solved by using the default method.

* For example, the Collection interface does not have a forEach method declaration. Thus adding such a method would simply break the whole collections API.

* Java 8 introduced the default method so that the Collection interface can have a default implementation of the forEach method without requiring the classes implementing this interface to implement the same.

