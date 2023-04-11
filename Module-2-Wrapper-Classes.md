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
<tr><td>boolean</td><td><a href="java-boolean">Boolean</a></td></tr>
<tr><td>char</td><td><a href="post/java-character">Character</a></td></tr>
<tr><td>byte</td><td><a href="java-byte">Byte</a></td></tr>
<tr><td>short</td><td><a href="java-short">Short</a></td></tr>
<tr><td>int</td><td><a href="java-integer">Integer</a></td></tr>
<tr><td>long</td><td><a href="java-long">Long</a></td></tr>
<tr><td>float</td><td><a href="java-float">Float</a></td></tr>
<tr><td>double</td><td><a href="java-double">Double</a></td></tr>
</tbody></table>


