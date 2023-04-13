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

## Supplier, Consumer and Biconsumer

Supplier, Consumer, and BiConsumer are functional interfaces that provide a way of working with inputs and outputs in a functional and type-safe manner.

**Supplier<T>:** It is a functional interface that represents a supplier of results. It has a single method get() that takes no arguments and returns a result of type T. It is used to generate or supply data.

For example, consider the following code that uses a Supplier to generate a random number between 1 and 10:
```java
Supplier<Integer> randomNumber = () -> (int) (Math.random() * 10) + 1;
int number = randomNumber.get();
System.out.println(number); // Prints a random number between 1 and 10
```
**Consumer<T>:** It is a functional interface that represents an operation that accepts a single input argument of type T and returns no result. It has a single method accept(T t) that takes an input argument of type T and performs some operation on it. It is used to consume data.
For example, consider the following code that uses a Consumer to print out each element of a list:
```java
List<String> list = Arrays.asList("apple", "banana", "cherry");
Consumer<String> printElement = s -> System.out.println(s);
list.forEach(printElement); // Prints "apple", "banana", "cherry"
```
**BiConsumer<T, U>:** It is a functional interface that represents an operation that accepts two input arguments of types T and U and returns no result. It has a single method accept(T t, U u) that takes two input arguments of types T and U and performs some operation on them. It is used to consume data.
For example, consider the following code that uses a BiConsumer to print out each key-value pair of a map:
```java
Map<String, Integer> map = new HashMap<>();
map.put("apple", 1);
map.put("banana", 2);
map.put("cherry", 3);
BiConsumer<String, Integer> printKeyValue = (k, v) -> System.out.println(k + ": " + v);
map.forEach(printKeyValue); // Prints "apple: 1", "banana: 2", "cherry: 3"
```
In summary, Supplier is used to generate or supply data, Consumer is used to consume data, and BiConsumer is used to consume two pieces of data at once.

## Predicate and BiPredicate

Predicate and BiPredicate are functional interfaces that represent a boolean-valued function of one argument and two arguments respectively. They are often used in stream operations and filtering.

**Predicate<T>:** It is a functional interface that represents a boolean-valued function that takes an argument of type T and returns a boolean. It has a single method test(T t) that takes an argument of type T and returns a boolean value indicating whether the given argument satisfies the condition.

For example, consider the following code that uses a Predicate to filter out all even numbers from a list:
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
Predicate<Integer> isEven = n -> n % 2 == 0;
List<Integer> evenNumbers = numbers.stream()
                                   .filter(isEven)
                                   .collect(Collectors.toList());
System.out.println(evenNumbers); // Prints [2, 4]
```
Here, the filter() method takes a Predicate<Integer> as an argument to filter out all even numbers from the list.

**BiPredicate<T, U>:** It is a functional interface that represents a boolean-valued function that takes two arguments of types T and U and returns a boolean. It has a single method test(T t, U u) that takes two arguments of types T and U and returns a boolean value indicating whether the given arguments satisfy the condition.

For example, consider the following code that uses a BiPredicate to check if a given string starts with a certain prefix:

```java
BiPredicate<String, String> startsWith = (s, prefix) -> s.startsWith(prefix);
String str = "hello world";
boolean result = startsWith.test(str, "hello");
System.out.println(result); // Prints true
```
Here, the test() method takes two arguments of type String and returns a boolean value indicating whether the given string starts with the given prefix.

In summary, Predicate is used to evaluate a single argument and return a boolean value, and BiPredicate is used to evaluate two arguments and return a boolean value.

## Function and BiFunction

Function and BiFunction are functional interfaces that represent a function that takes one argument and two arguments respectively and produces a result. They are often used in stream operations, mapping and transforming data.

Function<T, R>: It is a functional interface that represents a function that takes an argument of type T and returns a result of type R. It has a single method apply(T t) that takes an argument of type T and returns a result of type R.

For example, consider the following code that uses a Function to convert a list of strings to uppercase:

```java
List<String> list = Arrays.asList("apple", "banana", "cherry");
Function<String, String> toUpperCase = s -> s.toUpperCase();
List<String> upperCaseList = list.stream()
                                 .map(toUpperCase)
                                 .collect(Collectors.toList());
System.out.println(upperCaseList); // Prints ["APPLE", "BANANA", "CHERRY"]
```

Here, the map() method takes a Function<String, String> as an argument to convert each string to uppercase.

**BiFunction<T, U, R>:** It is a functional interface that represents a function that takes two arguments of types T and U and returns a result of type R. It has a single method apply(T t, U u) that takes two arguments of types T and U and returns a result of type R.

For example, consider the following code that uses a BiFunction to concatenate two strings:

```java
BiFunction<String, String, String> concatenate = (s1, s2) -> s1 + s2;
String result = concatenate.apply("hello", "world");
System.out.println(result); // Prints "helloworld"
```
Here, the apply() method takes two arguments of type String and returns a concatenated string.

In summary, Function is used to transform an object of one type to another type, and BiFunction is used to transform two objects of different types to a third type.

## UnaryOperator and BinaryOperator

UnaryOperator and BinaryOperator are functional interfaces that extend the Function interface and represent operations that take one argument and two arguments respectively and produce a result of the same type.

**UnaryOperator<T>:** It is a functional interface that represents a function that takes an argument of type T and returns a result of type T. It has a single method apply(T t) that takes an argument of type T and returns a result of type T. The argument and the result have the same type.

For example, consider the following code that uses a UnaryOperator to increment a given number:

```java
UnaryOperator<Integer> increment = n -> n + 1;
int result = increment.apply(5);
System.out.println(result); // Prints 6
```
Here, the apply() method takes an argument of type Integer and returns the incremented value of the same type.

**BinaryOperator<T>:** It is a functional interface that represents a function that takes two arguments of type T and returns a result of type T. It has a single method apply(T t1, T t2) that takes two arguments of type T and returns a result of type T. The arguments and the result have the same type.
For example, consider the following code that uses a BinaryOperator to compute the maximum of two given numbers:

```java
BinaryOperator<Integer> max = (n1, n2) -> n1 > n2 ? n1 : n2;
int result = max.apply(5, 7);
System.out.println(result); // Prints 7
```
Here, the apply() method takes two arguments of type Integer and returns the maximum of the two values of the same type.

In summary, UnaryOperator and BinaryOperator are used to represent operations that take one argument and two arguments respectively and produce a result of the same type.

## Java Streams with Collections

Java Streams provide a concise and powerful way to perform various operations on collections, such as filtering, mapping, reducing, and more. Here are some examples of using Java Streams with collections:

**Filtering:** We can use the filter() method to select elements that satisfy a given condition. For example, let's say we have a list of numbers and we want to select only the even ones:
```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);
List<Integer> evenNumbers = numbers.stream()
                                    .filter(n -> n % 2 == 0)
                                    .collect(Collectors.toList());
System.out.println(evenNumbers); // Prints [2, 4, 6]
```
Here, we use the stream() method to obtain a stream of the list elements, and then use the filter() method to select only the even numbers. Finally, we use the collect() method to collect the results into a new list.

**Mapping:** We can use the map() method to transform each element of a collection into another form. For example, let's say we have a list of strings and we want to obtain a list of their lengths:
```java
List<String> words = Arrays.asList("apple", "banana", "cherry");
List<Integer> lengths = words.stream()
                              .map(s -> s.length())
                              .collect(Collectors.toList());
System.out.println(lengths); // Prints [5, 6, 6]
```
Here, we use the map() method to apply the length() method to each string and obtain a stream of their lengths. Finally, we use the collect() method to collect the results into a new list.

**Reducing:** We can use the reduce() method to combine all elements of a collection into a single value. For example, let's say we have a list of numbers and we want to compute their sum:

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
int sum = numbers.stream()
                 .reduce(0, (a, b) -> a + b);
System.out.println(sum); // Prints 15
```
Here, we use the reduce() method with an initial value of 0 and a lambda expression that adds two values together to obtain their sum. The reduce() method returns the final result of the computation.
