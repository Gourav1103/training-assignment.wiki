# Java Collections 

## HashCode and Equals methods

### HashCode method

In java, hashCode() is a method defined in the Object class that returns an integer value representing the hash code of an object. The hash code is used by certain data structures, such as HashMap, HashSet, and HashTable, to quickly locate an object in a collection.

The default implementation of hashCode() in the Object class returns a unique integer value based on the memory address of the object. However, it is recommended that you override the hashCode() method when you create custom classes, because the default implementation may not produce unique hash codes for distinct objects with the same value.

When overriding hashCode(), the implementation should follow two general rules:
* If two objects are equal according to the equals() method, they must return the same hash code.
* If two objects are not equal according to the equals() method, they should return different hash codes, but this is not a requirement, as hash collisions can occur.

Here is an example of how to implement hashCode() for a custom class:

```java
public class MyClass {
    private int x;
    private String y;

    // constructor, getters, setters, etc.

    @Override
    public int hashCode() {
        int result = 17;
        result = 31 * result + x;
        result = 31 * result + (y != null ? y.hashCode() : 0);
        return result;
    }
}
```

In this example, we use a common algorithm for generating hash codes:

* Initialize the result to a prime number (such as 17).
* For each significant field in the object (in this case, x and y), multiply the result by another prime number (such as 31) and add the hash code of the field.
* Return the final result.
* This algorithm produces a relatively unique hash code for an object based on its fields, and is commonly used in practice.
   
### Equals method 
In java, equals() is a method defined in the Object class that is used to compare two objects for equality. The default implementation of equals() in the Object class compares two objects based on their memory addresses. However, in most cases, you will want to override the equals() method in your custom classes to define equality based on the values of their fields.

When overriding equals(), there are several general rules that should be followed:

* Reflexive: x.equals(x) should always return true.
* Symmetric: If x.equals(y) returns true, then y.equals(x) should also return true.
* Transitive: If x.equals(y) returns true and y.equals(z) returns true, then x.equals(z) should also return true.
* Consistent: Multiple invocations of x.equals(y) should consistently return true or consistently return false, as long as the objects being compared have not been modified.
* Null comparison: x.equals(null) should always return false.

 Example of how to implement equals() for a custom class:

```java
public class MyClass {
    private int x;
    private String y;

    // constructor, getters, setters, etc.

    @Override
    public boolean equals(Object obj) {
        if (this == obj) {
            return true;
        }
        if (obj == null || getClass() != obj.getClass()) {
            return false;
        }
        MyClass myClass = (MyClass) obj;
        return x == myClass.x && Objects.equals(y, myClass.y);
    }
}
```
In this example, we first check if the object being compared is the same object as the current object using the == operator. If it is, we can return true immediately.

Next, we check if the object being compared is null or of a different class than the current object. If either of these conditions is true, we can return false immediately.

Finally, we cast the object being compared to the same class as the current object, and compare the values of their fields using the == operator for primitive types and Objects.equals() for objects.


## Collections classes 

In Java, the Collection framework provides a set of interfaces and classes that are used to represent and manipulate collections of objects. Some of the main interfaces in the Collection framework are:

* **Collection:** This is the root interface in the Collection hierarchy. It represents a group of objects, known as elements. The Collection interface provides basic operations such as adding and removing elements, checking if an element is present in the collection, and iterating over the elements.

* **List:** This is a sub-interface of Collection, which represents an ordered collection of elements. List allows duplicate elements, and provides additional operations such as accessing elements by index and searching for elements.

* **Set:** This is another sub-interface of Collection, which represents an unordered collection of unique elements. Set does not allow duplicate elements, and provides operations for checking if an element is present in the set and performing set operations such as union, intersection, and difference.

* **Map:** This is an interface that represents a collection of key-value pairs. Each key must be unique, and the keys and values can be of any object type. Map provides operations for adding and removing key-value pairs, checking if a key is present in the map, and iterating over the keys and values.

Some of the main classes that implement these interfaces are:

* **ArrayList:** This is a class that implements the List interface using a resizable array. ArrayList allows fast random access to elements by index, but slower performance for inserting or removing elements in the middle of the list.

* **LinkedList:** This is another class that implements the List interface, but uses a linked list data structure instead of an array. LinkedList allows fast insertion and removal of elements in the middle of the list, but slower performance for random access.

* **HashSet:** This is a class that implements the Set interface using a hash table data structure. HashSet provides constant-time performance for adding, removing, and checking if an element is present in the set, but does not guarantee any particular order for the elements.

* **TreeMap:** This is a class that implements the Map interface using a red-black tree data structure. TreeMap provides sorted order for the keys, and allows fast operations for adding, removing, and searching for key-value pairs.

![image](https://user-images.githubusercontent.com/98448110/231576286-08049cf7-b18d-4fe0-8f09-f2ba29496499.png)

In addition to the basic Collection interfaces and classes, Java provides a set of utility classes in the Collections framework that provide additional functionality for working with collections. Here are some of the main utility classes in the Collections framework:

* **Collections:** This is a class that provides a set of static methods for working with collections, such as sorting, searching, shuffling, and reversing collections. For example, you can use the Collections.sort() method to sort a list in ascending order.

* **Arrays:** This is a class that provides a set of static methods for working with arrays, such as sorting, searching, and filling arrays. For example, you can use the Arrays.sort() method to sort an array in ascending order.

* **Comparator:** This is an interface that defines a comparison function that can be used to order elements in a collection. You can use the Comparator interface to specify a custom ordering for a collection. For example, you can define a Comparator that orders strings by length.

* **Iterator:** This is an interface that provides methods for iterating over the elements in a collection. The Iterator interface allows you to loop over the elements in a collection and perform operations on them. For example, you can use the Iterator interface to remove all the null elements from a list.

* **ListIterator:** This is a sub-interface of Iterator that provides additional methods for iterating over the elements in a list, such as iterating in both directions and adding or removing elements during iteration.

* **Enumeration:** This is an older interface that is similar to Iterator, but is only used with legacy code that predates the introduction of the Iterator interface.

* **Queue:** This is an interface that represents a collection that is designed for holding elements prior to processing. The Queue interface provides methods for adding and removing elements, and for inspecting the element at the head of the queue. There are several implementations of the Queue interface, such as LinkedList and PriorityQueue.

* These utility classes and interfaces provide a powerful set of tools for working with collections in Java. By understanding these classes and interfaces, you can write code that is more efficient, flexible, and expressive.

## Comparable and Comporator

The **Comparable** and **Comparator** interfaces in Java are used for sorting collections of objects. Both of these interfaces provide a way to define a custom ordering for objects, which can be used to sort them in a specific way.

**Comparable Interface**

The Comparable interface is used to define a natural ordering for objects of a class. When a class implements the Comparable interface, it provides a method called compareTo() which takes another object of the same class as an argument and returns an integer value that represents the ordering of the two objects. If the current object is less than the argument object, compareTo() should return a negative integer; if they are equal, compareTo() should return zero; and if the current object is greater than the argument object, compareTo() should return a positive integer. For example, the String class implements the Comparable interface, so you can sort a list of strings in ascending order using the Collections.sort() method.

**Comparator Interface**

The Comparator interface is used to define a custom ordering for objects of a class that does not implement the Comparable interface, or when you want to use a different ordering than the natural ordering provided by Comparable. When you create a Comparator, you define a method called compare() that takes two objects of the class being sorted and returns an integer value that represents the ordering of the two objects. If the first object is less than the second object, compare() should return a negative integer; if they are equal, compare() should return zero; and if the first object is greater than the second object, compare() should return a positive integer. For example, you can define a Comparator that sorts a list of Person objects by age, or by name.

To use Comparable or Comparator, you can pass an instance of the interface to the Collections.sort() method, which will use the defined ordering to sort the collection. We can also use the TreeSet or TreeMap classes, which automatically sort their elements using the natural ordering provided by Comparable, or a custom ordering provided by a Comparator.

## Generics

Generics in Java allow you to define classes, interfaces, and methods that can work with different types of objects. With generics, you can write code that is more flexible, type-safe, and reusable. Generics were introduced in Java 5 and have become an important feature of the Java programming language.

Here are some key concepts related to generics in Java:

* **Type Parameters:** Generics use type parameters to specify the type of objects that a class or method can work with. For example, you can define a class MyList<T> that takes a type parameter T to represent the type of elements stored in the list.

* **Wildcards:** Java provides a set of wildcard characters that allow you to specify more flexible type constraints for generics. For example, you can use the ? wildcard to specify a type that is unknown or unrestricted, or the extends and super keywords to specify upper and lower bounds on a type parameter.

* **Type Erasure:** Generics are implemented using type erasure, which means that the actual types of the objects are not known at runtime. Instead, the type parameters are replaced with their upper bound or erased to Object. This allows generic code to work with any type of object, but can also lead to some type-related errors at runtime.

* **Generic Classes and Interfaces:** You can define generic classes and interfaces that take one or more type parameters. For example, the List<T> interface represents a list of elements of type T, where T can be any type of object.

* **Generic Methods:** You can also define generic methods that take type parameters. For example, you can define a method public <T> void printList(List<T> list) that takes a list of elements of any type T and prints them to the console.

Generics provide many benefits to Java programmers, including increased type safety, code reuse, and flexibility. By using generics in your code, you can write more robust and maintainable software that can handle a wider range of input types and conditions


