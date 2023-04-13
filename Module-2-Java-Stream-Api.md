## Java Stream Api

Introduced in Java 8, the Stream API is used to process collections of objects. A stream is a sequence of objects that supports various methods which can be pipelined to produce the desired result.

**The features of Java stream are –**

* A stream is not a data structure instead it takes input from the Collections, Arrays or I/O channels.
* Streams don’t change the original data structure, they only provide the result as per the pipelined methods.
* Each intermediate operation is lazily executed and returns a stream as a result, hence various intermediate operations can be 
  pipelined. Terminal operations mark the end of the stream and return the result.

**Different Operations On Streams-**
Intermediate Operations:
* **map:** The map method is used to returns a stream consisting of the results of applying the given function to the elements 
    of this stream.
```java
   List number = Arrays.asList(2,3,4,5);
   List square = number.stream().map(x->x*x).collect(Collectors.toList());
```
* **filter:** The filter method is used to select elements as per the Predicate passed as argument.
```java
   List names = Arrays.asList("Reflection","Collection","Stream");
   List result = names.stream().filter(s->s.startsWith("S")).collect(Collectors.toList());
```
* **sorted:** The sorted method is used to sort the stream.
```java
   List names = Arrays.asList("Reflection","Collection","Stream");
   List result = names.stream().sorted().collect(Collectors.toList());
```
**Terminal Operations:**

* **collect:** The collect method is used to return the result of the intermediate operations performed on the stream.
```java   
   List number = Arrays.asList(2,3,4,5,3);
   Set square = number.stream().map(x->x*x).collect(Collectors.toSet());
```
* **forEach:** The forEach method is used to iterate through every element of the stream.
```java   
   List number = Arrays.asList(2,3,4,5);
   number.stream().map(x->x*x).forEach(y->System.out.println(y));
```
* **reduce:** The reduce method is used to reduce the elements of a stream to a single value.
  The reduce method takes a BinaryOperator as a parameter.
```java
   List number = Arrays.asList(2,3,4,5);
   int even = number.stream().filter(x->x%2==0).reduce(0,(ans,i)-> ans+i);
```
   Here ans variable is assigned 0 as the initial value and i is added to it .

## Lembda Expression

Lambda expressions are a feature introduced in Java 8 that allows you to define a small block of code that can be passed around as an object. Lambda expressions are used extensively in Java to provide a more concise and functional way of implementing interfaces with a single abstract method (SAM interfaces).

**The syntax for a lambda expression is:**
```java
(parameters) -> expression
```
Here, the parameters represent the input arguments to the lambda expression, and the expression is the code that gets executed when the lambda expression is invoked.

**For example:**

```java
interface MyInterface {
    void myMethod();
}
```

we can create an instance of this interface using a lambda expression as follows:
```java
MyInterface obj = () -> System.out.println("Hello World!");
```
Here, the lambda expression ( ) -> System.out.println("Hello World!") is used to implement the myMethod() of the MyInterface interface. The () specifies that there are no input arguments to the lambda expression, and the System.out.println("Hello World!") is the expression that gets executed when the lambda expression is invoked.

Lambda expressions can also have multiple input arguments and can be used with other functional interfaces that have more than one abstract method. Additionally, lambda expressions can capture variables from their enclosing scope, which makes them a powerful tool for functional programming in Java.

## Functional Interface

Functional interfaces play a critical role in Java Streams API, which provides a powerful and functional way of working with collections of data.

A functional interface is an interface that has a single abstract method (SAM interface). In Java Streams API, the functional interfaces are used to represent various operations that can be performed on a stream.

Some of the common functional interfaces used in Java Streams API include:

* **Predicate<T>:** It is a functional interface that takes an input argument of type T and returns a boolean value. It is used to filter elements from a stream based on a given condition.

* **Function<T, R>:** It is a functional interface that takes an input argument of type T and returns a result of type R. It is used to transform or map elements of a stream into a different type.

* **Consumer<T>:** It is a functional interface that takes an input argument of type T and performs some operation on it. It is used to consume elements of a stream.

* **Supplier<T>:** It is a functional interface that has no input arguments and returns a result of type T. It is used to provide a source of data for a stream.

* **Comparator<T>:** It is a functional interface that takes two input arguments of type T and returns an integer value. It is used to sort elements of a stream based on a given order.

Using functional interfaces in Java Streams API, we can create a pipeline of operations to perform on a stream of data. Each operation takes a functional interface as an argument, which defines the operation to be performed on the stream.

For example:
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
int result = numbers.stream()
                   .filter(n -> n % 2 == 0)
                   .map(n -> n * n)
                   .reduce(0, Integer::sum);
System.out.println(result); // Prints 20
```
Here, the filter() method takes a Predicate<Integer> functional interface as an argument to filter out all even numbers. The map() method takes a Function<Integer, Integer> functional interface to square each number. Finally, the reduce() method takes a BinaryOperator<Integer> functional interface to sum up all the squared even numbers.


