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
* As Java is close to C++ and C#, it makes it easy for programmers to switch to Java or vice versa

## Java Syntax
```java
public class Main {

  public static void main(String[] args) {
    
    System.out.println("Hello I am Gourav");
  
  }

 }
```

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


## Declarations and Access Control in Java

In Java, creating a variable is also referred to as declaring a variable. To create a variable in Java, you must specify its type and name. This blog will talk about how declaration in Java works and the steps to create (declare) a variable and its different types such as Local variables, Instance variables. We will also learn constructors, Java access modifiers.

**Source File Declaration:**

A Java file can have only one public class. If one source file contains a public class, the Java filename should be the public class name. Also, a Java source file can only have one package statement and unlimited import statements. The package statement (if any) must be the primary (non-comment) line during a source file and the import statements (if any) must come after the package and before the category declaration.


**Identifiers Declaration:**

Identifiers in Java can begin with a letter, an underscore, or a currency character. Other types of naming are not allowed. They can be of any length. Only in the case of JavaBeans methods, they must be named using CamelCase, and counting on the method’s purpose, must start with set, get, is, add, or remove. In Java, we have variables, methods, classes, packages, and interfaces as identifiers.
 
**Local Variables:**

The scope of local variables will be only within the given method or class. These variables should be initialized during declaration. Access modifiers cannot be applied to local variables. A local variable declaration will be as shown below:
```java
public static void main(String[] args)
{    
String helloMessage;    

helloMessage = “Hello, World!”;   

System.out.println(helloMessage);

}
```


**Instance Variables:**

Instance variables are values that can be defined inside the class but outside the methods and begin to live when the class is defined.

Here, unlike local variables, we don’t need to assign initial values.
* It can be defined as public, private, and protected.
* It can be defined as a final.
* It cannot be defined as abstract and static.

An example can be shown as below:
```java
class Page {  

public String pageName;  

// instance variable with public access  

private int pageNumber;  

// instance variable with private access

}
```

**Constructors:**

We use the constructor to create new objects. Each class is built by the compiler, even if we do not create a constructor defined in itself. constructors can take arguments, including methods and variable arguments. They must have the same name as the name of the class in which it is defined. They can be defined as public, protected, or private. Static cannot be defined because it has a responsibility to create objects. Since it cannot be overridden, it cannot be defined as final and abstract.

**Static:**

It allows invoking the variable and method that it defines without the need for any object. Abstract and static cannot be defined together, because the method presented as static can be called without creating objects and by giving parameters directly. The abstract is called to override a method. Abstract and static cannot be used together because static has different purposes in this respect.


**ENUM:**

It is a structure that allows a variable to be constrained to be predefined by one value. With Enum’s getValues method, we can reach all values of enums. This is the most effective way to define and use constants in our Java program.


**Features of Java Class Modifiers (non-access):**

* Classes can be defined as final, abstract, or strict.
* Classes cannot be defined as both final and abstract.
* Subclasses of the final classes cannot be created.
* Instances of abstract classes are not created.
* Even if there is one abstract method in a class, this class should also be defined as abstract.
* The abstract class can contain both the non-abstract method and abstract method, or it may not contain any abstract method.
* All abstract methods should be overridden by the first concrete (non-abstract) class that extends the abstract class.


## Java Class Access Modifiers:

Access modifiers are an important part of a declaration that can be accessed outside the class or package in which it is made. Access modifiers enable you to decide whether a declaration is limited to a particular class, a class including its subclasses, a package, or if it is freely accessible. Java language has four access modifiers: public, protected, and private.
 


* **Public:** Enables a class or interfaces to be located outside of its package. It also permits a variable, method, or constructor to be located anywhere its class may be accessed.
* **Protected:** Enables a variable, method, or constructor to be accessed by classes or interfaces of the same package or by subclasses of the class in which it is declared.
* **Private:** Prevents a variable, method, or constructor from being accessed only from within the class in which it is declared.
* **Default:** The default access occurs when none of the above access specifiers are specified. In such a case, the member is accessible within the package but not without the Java package.

## Control Statements
 
Java compiler executes the code from top to bottom. The statements in the code are executed according to the order in which they appear. However, Java provides statements that can be used to control the flow of Java code. Such statements are called control flow statements. It is one of the fundamental features of Java, which provides a smooth flow of program.

Java provides three types of control flow statements.

1. Decision Making statements
 * if statements
 * switch statement
2. Loop statements
 * do while loop
 * while loop
 * for loop
 * for-each loop
3. Jump statements
 * break statement
 * continue statement

**Decision-Making statements:**
As the name suggests, decision-making statements decide which statement to execute and when. Decision-making statements evaluate the Boolean expression and control the program flow depending upon the result of the condition provided. There are two types of decision-making statements in Java, i.e., If statement and switch statement.

**1) If Statement:**
In Java, the "if" statement is used to evaluate a condition. The control of the program is diverted depending upon the specific condition. The condition of the If statement gives a Boolean value, either true or false. In Java, there are four types of if-statements given below.

  1. Simple if statement
  2. if-else statement
  3. if-else-if ladder
  4. Nested if-statement

  * if-else statement
    The if-else statement is an extension to the if-statement, which uses another block of code, i.e., else block. The else 
    block is executed if the condition of the if-block is evaluated as false.
    
    Syntax:
```java
     if(condition) {  

      statement 1; //executes when condition is true   

      }  

     else{  

      statement 2; //executes when condition is false   

      } 
```
    
  * if-else-if ladder:
    The if-else-if statement contains the if-statement followed by multiple else-if statements. In other words, we can say that 
    it is the chain of if-else statements that create a decision tree where the program may enter in the block of code where 
    the condition is true. We can also define an else statement at the end of the chain. 
    
    **Syntax of if-else-if statement is given below.**
```java
      if(condition 1) {    

       statement 1; //executes when condition 1 is true   

        }  

       else if(condition 2) {  

       statement 2; //executes when condition 2 is true   
    
       }  
    
      else {  

       statement 2; //executes when all the conditions are false   

      }  
 ```   
**2)Switch Statement:**
In Java, Switch statements are similar to if-else-if statements. The switch statement contains multiple blocks of code called cases and a single case is executed based on the variable which is being switched. The switch statement is easier to use instead of if-else-if statements. It also enhances the readability of the program.
 
 The syntax to use the switch statement is given below.
 ```java
   switch (expression) {
    
    case value_1:
        
    // statements_1;
        
    break;
    
    case value_2:
        
    // statements_2;
      
    break;
    
    .....
    
    .....
    
    default:
        
    // default_statements;
     
    break;

   }
```

**Loop Statements**

 Looping in programming languages is a feature which facilitates the execution of a set of instructions/functions repeatedly 
 while some condition evaluates to true. Java provides three ways for executing the loops. While all the ways provide similar 
 basic functionality, they differ in their syntax and condition checking time.

 java provides Three types of Conditional statements this second  type is loop statement.
 
*  **while loop:** A while loop is a control flow statement that allows code to be executed repeatedly based on a given Boolean 
               condition. The while loop can be thought of as a repeating if statement.
   
   **Syntax:**
   ```java 
     while (boolean condition)

     {

      loop statements...

     }   
   ```

 * **for loop:** for loop provides a concise way of writing the loop structure. Unlike a while loop, a for statement consumes 
                 the initialization, condition and increment/decrement in one line thereby providing a shorter, easy to debug 
                 structure of looping. 
      
     **Syntax:**
```java
       for (initialization condition; testing condition;increment/decrement)

       {

        statement(s)

       }
```

 * **do while:** do while loop is similar to while loop with only difference that it checks for condition after executing the 
                 statements, and therefore is an example of Exit Control Loop. 
    
     **Syntax:**
   ```java   
       do

       {

        statements..

       }

       while (condition);

   ```

## Operators
 
 Java provides many types of operators which can be used according to the need. They are classified based on the functionality 
 they provide. Some of the types are:

* **Arithmetic Operators**
* **Unary Operators**
* **Assignment Operator**
* **Relational Operators**
* **Logical Operators**
* **Ternary Operator**
* **Bitwise Operators**
* **Shift Operators**
* **instance of operator**

 **1. Arithmetic Operators:** They are used to perform simple arithmetic operations on primitive data types. 

   *: Multiplication
   
   **/** : Division
   
   **%** : Modulo
   
   **+** : Addition
   
   **–** : Subtraction


 **2. Unary Operators:** Unary operators need only one operand. They are used to increment, decrement or negate a value. 
   
   **– : Unary minus**, used for negating the values.
   
   **+ : Unary plus**indicates the positive value (numbers are positive without this, however). It performs an automatic 
         conversion to int when the type of its operand is the byte, char, or short. 
   
   **++ : Increment operator**, used for incrementing the value by 1. There are two varieties of increment operators. 
     
       * Post-Increment: Value is first used for computing the result and then incremented.
     
       * Pre-Increment: Value is incremented first, and then the result is computed.

   **– – : Decrement operator**, used for decrementing the value by 1. There are two varieties of decrement operators. 
     
       * Post-decrement: Value is first used for computing the result and then decremented.
     
       * Pre-Decrement:** Value is decremented first, and then the result is computed.
   
   **! : Logical not operator**, used for inverting a boolean value. 

 

 **3. Assignment Operator:** ‘=’ Assignment operator is used to assigning a value to any variable. It has a right to left 
                          associativity, i.e. value given on the right-hand side of the operator is assigned to the variable on 
                          the left, and therefore right-hand side value must be declared before using it or should be a 
                          constant. 

 **5. Logical Operators:** These operators are used to perform “logical AND” and “logical OR” operations, i.e., a function similar to AND gate and OR gate in digital electronics. One thing to keep in mind is the second condition is not evaluated if the first one is false, i.e., it has a short-circuiting effect. Used extensively to test for several conditions for making a decision. Java also has “Logical NOT”, which returns true when the condition is false and vice-versa

**Conditional operators are:**

**&&, Logical AND:** returns true when both conditions are true.

**||, Logical OR:** returns true if at least one condition is true.

**!, Logical NOT:** returns true when a condition is false and vice-versa


 **9. instanceof operator:** The instance of the operator is used for type checking. It can be used to test if an object is an instance of a class, a subclass, or an interface. 

**General format-**

`object instance of class/subclass/interface`


## Exception Handling

Exception Handling in Java is one of the effective means to handle the runtime errors so that the regular flow of the application can be preserved. Java Exception Handling is a mechanism to handle runtime errors such as ClassNotFoundException, IOException, SQLException, RemoteException, etc.

Exception is an unwanted or unexpected event, which occurs during the execution of a program, i.e. at run time, that disrupts the normal flow of the program’s instructions. Exceptions can be caught and handled by the program. When an exception occurs within a method, it creates an object. This object is called the exception object. It contains information about the exception, such as the name and description of the exception and the state of the program when the exception occurred.

### **Major reasons why an exception Occurs**
* Invalid user input
* Device failure
* Loss of network connection
* Physical limitations (out of disk memory)
* Code errors
* Opening an unavailable file

Errors represent irrecoverable conditions such as Java virtual machine (JVM) running out of memory, memory leaks, stack overflow errors, library incompatibility, infinite recursion, etc. Errors are usually beyond the control of the programmer, and we should not try to handle errors.
differences between Error and Exception that is as follows: 

* **Error**: An Error indicates a serious problem that a reasonable application should not try to catch.
* **Exception**: Exception indicates conditions that a reasonable application might try to catch.

Exception Hierarchy
All exception and error types are subclasses of class Throwable, which is the base class of the hierarchy. One branch is headed by Exception. This class is used for exceptional conditions that user programs should catch. NullPointerException is an example of such an exception. Another branch, Error is used by the Java run-time system([JVM](https://www.geeksforgeeks.org/jvm-works-jvm-architecture/)) to indicate errors having to do with the run-time environment itself(JRE). StackOverflowError is an example of such an error.

**Exception Hierarchy in Java**

![image](https://user-images.githubusercontent.com/98448110/229677469-3cb67927-50b6-4a2a-a341-e92bd8191999.png)

### How Programmer Handles an Exception?

Customized Exception Handling: Java exception handling is managed via five keywords: **try**, **catch**, **throw**, **throws**, and **finally**. Briefly, here is how they work. Program statements that you think can raise exceptions are contained within a try block. If an exception occurs within the try block, it is thrown. Your code can catch this exception (using catch block) and handle it in some rational manner. System-generated exceptions are automatically thrown by the Java run-time system. To manually throw an exception, use the keyword throw. Any exception that is thrown out of a method must be specified as such by a throws clause. Any code that absolutely must be executed after a try block completes is put in a finally block.

**How to Use the try-catch Clause?**
```java
 try {

 // block of code to monitor for errors

 // the code you think can raise an exception

 } catch (ExceptionType1 exOb) {

 // exception handler for ExceptionType1

 } catch (ExceptionType2 exOb) {

 // exception handler for ExceptionType2

 }

 // optional

 finally {  // block of code to be executed after try block ends 

 }
```

### **try block with resources**

 In Java, the Try-with-resources statement is a try statement that declares one or more resources in it. A resource is an object that must be closed once your program is done using it. For example, a File resource or a Socket connection resource.  The try-with-resources statement ensures that each resource is closed at the end of the statement execution. If we don’t close the resources, it may constitute a resource leak and also the program could exhaust the resources available to it. 

You can pass any object as a resource that implements java.lang.AutoCloseable, which includes all objects which implement java.io.Closeable.

By this, now we don’t need to add an extra finally block for just passing the closing statements of the resources. The resources will be closed as soon as the try-catch block is executed.

**Syntax: Try-with-resources**
 ```java
  try(declare resources here) {

  // use resources

  }

  catch(FileNotFoundException e) {

  // exception handling

  }
```

### Custom Exception

 An exception is an issue (run time error) that occurred during the execution of a program. When an exception occurred the program gets terminated abruptly and, the code past the line that generated the exception never gets executed.

Java provides us the facility to create our own exceptions which are basically derived classes of Exception. Creating our own Exception is known as a custom exception or user-defined exception. Basically, Java custom exceptions are used to customize the exception according to user needs. In simple words, we can say that a User-Defined Exception or custom exception is creating your own exception class and throwing that exception using the ‘throw’ keyword.



## Input-Output in Java

Java brings various Streams with its I/O package that helps the user to perform all the input-output operations. These streams support all the types of objects, data-types, characters, files etc to fully execute the I/O operations.

  ![image](https://user-images.githubusercontent.com/98448110/229992003-95d3a91b-8f7d-47f9-94fc-cabe79044264.png)


**Types of Stream**

**1.Depending on the type of operations** , streams can be divided into two primary classes:
* Input Stream: These streams are used to read data that must be taken as an input from a source array or file or any peripheral device. For eg., FileInputStream, BufferedInputStream, ByteArrayInputStream etc.

* Output Stream: These streams are used to write data as outputs into an array or file or any output peripheral device. For eg., FileOutputStream, BufferedOutputStream, ByteArrayOutputStream etc.


**2.Depending on the types of file**, Streams can be divided into two primary classes which can be further divided into other 
 classes as can be seen through the diagram below followed by the explanations.
 
 * ByteStream: This is used to process data byte by byte (8 bits). Though it has many classes, the FileInputStream and the FileOutputStream are the most popular ones. The FileInputStream is used to read from the source and FileOutputStream is used to write to the destination. 

* CharacterStream: In Java, characters are stored using Unicode conventions. Character stream automatically allows us to read/write data character by character. Though it has many classes, the FileReader and the FileWriter are the most popular ones. FileReader and FileWriter are character streams used to read from the source and write to the destination respectively.



