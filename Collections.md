## **What is the Collection framework in Java?**
Collection Framework is a combination of classes and interface, which is used to store and manipulate the data in the form of objects. It provides various classes such as ArrayList, Vector, Stack, and HashSet, etc. and interfaces such as List, Queue, Set, etc. for this purpose.

## **List out some benefits of Collections framework?**
* Reduced development effort by using core collection classes rather than implementing our own collection classes.
* Code quality is enhanced with the use of well tested collections framework classes.
* Reduced effort for code maintenance by using collection classes shipped with JDK.
* Reusability and Interoperability

## **What are the basic interfaces of Java Collections Framework?**
* **Collection** is the root of the collection hierarchy. A collection represents a group of objects known as its elements. The Java platform doesn’t provide any direct implementations of this interface.

***

``` Java
public interface Set<E> extends Collection<E>  
```
* **Set** is a collection that cannot contain duplicate elements. This interface models the mathematical set abstraction and is used to represent sets, such as the deck of cards.
* Implementing Classes: HashSet, LinkedHashSet, TreeSet, EnumSet

***

``` Java
public interface List<E> extends Collection<E>  
```
* **List** is an ordered collection and can contain duplicate elements. You can access any element from it’s index. List is more like array with dynamic length
* Implementing classes: ArrayList, LinkedList, Stack, Vector

***

```Java
public interface Map<K,V>
```
* A **Map** is an object that maps keys to values. A map cannot contain duplicate keys: Each key can map to at most one value. IT DOES NOT EXTEND COLLECTIONS. IT IS PART OF THE COLLECTIONS FRAMEWORK. 
* Implementing classes: ConcurrentHashMap, HashMap, Hashtable, TreeMap

-- Although Map interface and it’s implementations are part of Collections Framework, Map are not collections and collections are not Map.

-- If Map extends Collection interface, then where are the elements? Map contains key-value pairs and it provides methods to retrieve list of Keys or values as Collection but it doesn’t fit into the “group of elements” paradigm.

***

Some other interfaces are **Queue**, **Dequeue**, **Iterator**, **SortedSet**, **SortedMap** and **ListIterator**.


## **What is the difference between List and Set?**
The List and Set both extend the collection interface. However, there are some differences between the both which are listed below:
* The List can contain duplicate elements whereas Set includes unique items.
* The List is an ordered collection which maintains the insertion order whereas Set is an unordered collection which does not preserve the insertion order.
* The List interface contains a single legacy class which is Vector class whereas Set interface does not have any legacy class.
* The List interface can allow n number of null values whereas Set interface only allows a single null value.

## **What is Java Priority Queue?**
* PriorityQueue is an unbounded queue based on a priority heap and the elements are ordered in their natural order or we can provide Comparator for ordering at the time of creation. 
* PriorityQueue doesn’t allow null values and we can’t add any object that doesn’t provide natural ordering or we don’t have any comparator for them for ordering. 
* Java PriorityQueue is not thread-safe and provided O(log(n)) time for enqueing and dequeing operations.

## **How can we create a synchronized collection from given collection?**
We can use Collections.synchronizedCollection(Collection c) to get a synchronized (thread-safe) collection backed by the specified collection.

## **While passing a Collection as argument to a function, how can we make sure the function will not be able to modify it?**
* We can create a read-only collection using 
``` Java
Collections.unmodifiableCollection(Collection c) 
```
method before passing it as argument, this will make sure that any operation to change the collection will throw **UnsupportedOperationException**.

## **What is Collections Class?**
* java.util.Collections is a utility class consists exclusively of static methods that operate on or return collections. It contains polymorphic algorithms that operate on collections, “wrappers”, which return a new collection backed by a specified collection, and a few other odds and ends.
* This class contains methods for collection framework algorithms, such as binary search, sorting, shuffling, reverse etc.

## **What is Queue and Stack, list their differences?**
* Both Queue and Stack are used to store data before processing them. 
* java.util.Queue is an interface whose implementation classes are present in java concurrent package. 
* Queue allows retrieval of element in First-In-First-Out (FIFO) order but it’s not always the case. There is also Deque interface that allows elements to be retrieved from both end of the queue.
* Stack is similar to queue except that it allows elements to be retrieved in Last-In-First-Out (LIFO) order.
* Stack is a class that extends Vector whereas Queue is an interface.

## **Which collection classes are thread-safe?**
* **Vector**, **Hashtable**, **Properties **and **Stack **are synchronized classes, so they are thread-safe and can be used in multi-threaded environment. 

## **What is an Iterator?**
* Iterator interface provides methods to iterate over any Collection. 
* We can get iterator instance from a Collection using iterator() method. 
* Iterator takes the place of Enumeration in the Java Collections Framework. 
* Iterators allow the caller to remove elements from the underlying collection during the iteration. 
* Java Collection iterator provides a generic way for traversal through the elements of a collection and implements Iterator Design Pattern.

## **What is the difference between HashMap and Hashtable?**

