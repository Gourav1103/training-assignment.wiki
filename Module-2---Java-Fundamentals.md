# Introduction of Java 
Java is a popular programming language, created in 1995.

It is owned by Oracle, and more than 3 billion devices run Java.

It is used for:

* Mobile applications (specially Android apps)
* Desktop applications
* Web applications
* Web servers and application servers
* Games
* Database connection
And much, much more!

## Why Use Java?

* Java works on different platforms (Windows, Mac, Linux, Raspberry Pi, etc.)
* It is one of the most popular programming language in the world
* It has a large demand in the current job market
* It is easy to learn and simple to use
* It is open-source and free
* It is secure, fast and powerful
* It has a huge community support (tens of millions of developers)
* Java is an object oriented language which gives a clear structure to programs and allows code to be reused, lowering development costs
* As Java is close to [C++](https://www.w3schools.com/cpp/default.asp) and [C#](https://www.w3schools.com/cs/default.asp), it makes it easy for programmers to switch to Java or vice versa

## Java Syntax

`public class Main {`

  `public static void main(String[] args) {`
    
    System.out.println("Hello I am Gourav");
  
  `}`

 `}`

**The main Method**

The main() method is required and you will see it in every Java program:

`public static void main(String[] args)`

Any code inside the main() method will be executed.

Every program must contain the main() method.


## Java Variables

Variables are containers for storing data values.

In Java, there are different types of variables, for example:

* **String** - stores text, such as "Hello". String values are surrounded by double quotes
* **int** - stores integers (whole numbers), without decimals, such as 123 or -123
* **float** - stores floating point numbers, with decimals, such as 19.99 or -19.99
* **char** - stores single characters, such as 'a' or 'B'. Char values are surrounded by single quotes
* **boolean** - stores values with two states: true or false

## Data Types in Java

Data types are divided into two groups:

**Primitive data types** - includes byte, short, int, long, float, double, boolean and char.

**Non-primitive data types** - such as String, Arrays and Classes.

### Primitive Data Types

A primitive data type specifies the size and type of variable values, and it has no additional methods.

There are eight primitive data types in Java:

<html>
<body>
<div>
<table class="ws-table-all notranslate">
<tbody><tr>
<th style="width:20%">Data Type</th>
<th style="width:17%">Size</th>
<th style="width:63%">Description</th>
</tr>
<tr>
<td><code class="w3-codespan">byte</code></td>
<td>1 byte</td>
<td>Stores whole numbers from -128 to 127</td>
</tr>
<tr>
<td><code class="w3-codespan">short</code></td>
<td>2 bytes</td>
<td>Stores whole numbers from -32,768 to 32,767</td>
</tr>
<tr>
<td><code class="w3-codespan">int</code></td>
<td>4 bytes</td>
<td>Stores whole numbers from -2,147,483,648 to 2,147,483,647</td>
</tr>
<tr>
<td><code class="w3-codespan">long</code></td>
<td>8 bytes</td>
<td>Stores whole numbers from -9,223,372,036,854,775,808 to 
9,223,372,036,854,775,807</td>
</tr>
<tr>
<td><code class="w3-codespan">float</code></td>
<td>4 bytes</td>
<td>Stores fractional numbers. Sufficient for 
storing 6 to 7 decimal digits</td>
</tr>
<tr>
<td><code class="w3-codespan">double</code></td>
<td>8 bytes</td>
<td>Stores fractional numbers. Sufficient for 
storing 15 decimal digits</td>
</tr>
<tr>
<td><code class="w3-codespan">boolean</code></td>
<td>1 bit</td>
<td>Stores true or false values</td>
</tr>
<tr>
<td><code class="w3-codespan">char</code></td>
<td>2 bytes</td>
<td>Stores a single character/letter or ASCII values</td>
</tr>

</tbody>
</table>
</div>
</body>
</html>


### Non-Primitive Data Types

Non-primitive data types are called reference types because they refer to objects.

The main difference between primitive and non-primitive data types are:

* Primitive types are predefined (already defined) in Java. Non-primitive types are created by the programmer and is not defined by Java (except for String).
* Non-primitive types can be used to call methods to perform certain operations, while primitive types cannot.
* A primitive type has always a value, while non-primitive types can be null.
* A primitive type starts with a lowercase letter, while non-primitive types starts with an uppercase letter.
* The size of a primitive type depends on the data type, while non-primitive types have all the same size.


## Java Type Casting

Type casting is when you assign a value of one primitive data type to another type.

In Java, there are two types of casting:

**Widening Casting (automatically)** - converting a smaller type to a larger type size
byte -> short -> char -> int -> long -> float -> double

**Narrowing Casting (manually)** - converting a larger type to a smaller size type
double -> float -> long -> int -> char -> short -> byte


