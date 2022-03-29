HashMap Internals
In this section, we'll look at how HashMap works internally and what are the benefits of using HashMap instead of a simple list, for example.

As we've seen, we can retrieve an element from a HashMap by its key. One approach would be to use a list, iterate over all elements, and return when we find an element for which the key matches. Both the time and space complexity of this approach would be O(n).

With HashMap, we can achieve an average time complexity of O(1) for the put and get operations and space complexity of O(n). Let's see how that works.

**The Hash Code and Equals**
Instead of iterating over all its elements, HashMap attempts to calculate the position of a value based on its key.

**HashMap stores elements in so-called buckets and the number of buckets is called capacity.**

**When we put a value in the map, the key's hashCode() method is used to determine the bucket in which the value will be stored.**

**To retrieve the value, HashMap calculates the bucket in the same way – using hashCode(). Then it iterates through the objects found in that bucket and use key's equals() method to find the exact match.**