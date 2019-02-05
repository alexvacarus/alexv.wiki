**https://www.hackerrank.com/challenges/java-factory/problem**

Factory design pattern is used when we have a super class with multiple sub-classes and based on input, we need to return one of the sub-class.

**Factory Design Pattern Advantages**
* Factory design pattern provides approach to code for interface rather than implementation.
* Factory pattern removes the instantiation of actual implementation classes from client code. 
* Factory pattern makes our code more robust, less coupled and easy to extend.
* Factory pattern provides abstraction between implementation and client classes through inheritance.

**Factory Design Pattern Examples in JDK**
* java.util.Calendar
* ResourceBundle 
* NumberFormat getInstance()
* valueOf() method in wrapper classes like Boolean, Integer etc.


Example:
``` java
interface Food {
    public String getType();
}

class Pizza implements Food {
    public String getType() {
        return "Someone ordered a Fast Food!";
    }
}

class Cake implements Food {
    public String getType() {
        return "Someone ordered a Dessert!";
    }
}
	
class FoodFactory {
    public Food getFood(String order) {
        if("pizza".equals(order)){
            return new Pizza();
        } else if ("cake".equals(order)) {
            return new Cake();
        }
        return null;
    }
}
```