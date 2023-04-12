# Wrapper Class in Java

The **wrapper** class in Java provides the mechanism to convert primitive into object and object into primitive.

Since J2SE 5.0, autoboxing and unboxing feature convert primitives into objects and objects into primitives automatically. The automatic conversion of primitive into an object is known as **autoboxing** and vice-versa **unboxing**.

## Use Wrapper class in java

Java is an object-oriented programming language, so we need to deal with objects many times like in Collections, Serialization, Synchronization, etc. Let us see the different scenarios, where we need to use the wrapper classes.

Change the value in Method: Java supports only call by value. So, if we pass a primitive value, it will not change the original value. But, if we convert the primitive value in an object, it will change the original value.

* **Serialization**: We need to convert the objects into streams to perform the serialization. If we have a primitive value, we can convert it in objects through the wrapper classes.
* **Synchronization**: Java synchronization works with objects in Multithreading.
* **java.util package**: The java.util package provides the utility classes to deal with objects.
* **Collection Framework**: Java collection framework works with objects only. All classes of the collection framework (ArrayList, LinkedList, Vector, HashSet, LinkedHashSet, TreeSet, PriorityQueue, ArrayDeque, etc.) deal with objects only.


The eight classes of the java.lang package are known as wrapper classes in Java. The list of eight wrapper classes are given below:

<table class="alt">
<tbody><tr><th>Primitive Type</th><th>Wrapper class</th></tr>
<tr><td>boolean</td><td>Boolean</td></tr>
<tr><td>char</td><td>Character</td></tr>
<tr><td>byte</td><td>Byte</td></tr>
<tr><td>short</td><td>Short</td></tr>
<tr><td>int</td><td>Integer</td></tr>
<tr><td>long</td><td>Long</td></tr>
<tr><td>float</td><td>Float</td></tr>
<tr><td>double</td><td>Double</td></tr>
</tbody></table>


## Autoboxing 

**Autoboxing** refers to the conversion of a primitive value into an object of the corresponding wrapper class is called autoboxing. For example, converting int to Integer class. 
The Java compiler applies autoboxing when a primitive value is: 
* Passed as a parameter to a method that expects an object of the corresponding wrapper class.
* Assigned to a variable of the corresponding wrapper class.

**Example:-**
 
```java
public class AutoboxingExample {
    public static void main(String[] args) {
        // autoboxing int to Integer
        Integer i = 10;
        
        // autoboxing double to Double
        Double d = 3.14;
        
        // autoboxing boolean to Boolean
        Boolean b = true;
        
        // autoboxing char to Character
        Character c = 'a';
        
        System.out.println(i);
        System.out.println(d);
        System.out.println(b);
        System.out.println(c);
    }
}

```

## Unboxing

Unboxing on the other hand refers to converting an object of a wrapper type to its corresponding primitive value. For example conversion of Integer to int. 

The Java compiler applies to unbox when an object of a wrapper class is: 
* Passed as a parameter to a method that expects a value of the corresponding primitive type.
* Assigned to a variable of the corresponding primitive type.

**Example:-**
```java
public class UnboxingExample {
    public static void main(String[] args) {
        // autoboxing int to Integer
        Integer i = 10;
        
        // unboxing Integer to int
        int j = i;
        
        // autoboxing double to Double
        Double d = 3.14;
        
        // unboxing Double to double
        double e = d;
        
        System.out.println(j);
        System.out.println(e);
    }
}
```