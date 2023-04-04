# Introduction of OOP

OOP stands for Object-Oriented Programming.

Procedural programming is about writing procedures or methods that perform operations on the data, while object-oriented programming is about creating objects that contain both data and methods.

Object-oriented programming has several advantages over procedural programming:

* OOP is faster and easier to execute
* OOP provides a clear structure for the programs
* OOP helps to keep the Java code DRY "Don't Repeat Yourself", and makes the code easier to maintain, modify and debug
* OOP makes it possible to create full reusable applications with less code and shorter development time

## Classes and Objects 

Java is an object-oriented programming language.

Everything in Java is associated with classes and objects, along with its attributes and methods. For example: in real life, a car is an object. The car has attributes, such as weight and color, and methods, such as drive and brake.

A Class is like an object constructor, or a "blueprint" for creating objects.

**Create Class**

 create a class, use the keyword class:

`class Main{`

 `int price=100; //variable`

`}`


**Create an Object**

In Java, an object is created from a class. We have already created the class named Main, so now we can use this to create objects.

To create an object of Main, specify the class name, followed by the object name, and use the keyword new:

`class Main{`

 `int price 100;`

   `public static void main(String args[]){`

    `Main main=new Main(); //object of class Main`

 `}`

`}`


**Multiple Objects**

You can create multiple objects of one class:

`class Main{`

`int price = 100;`

`public static void main(String args[]){`

`Main main1=new Main();`

`Main main2=new Main();`

`Main main3=new Main();`

`Main main4=new Main();`

`}`

`}`


## Encapsulation

Encapsulation is a fundamental concept in object-oriented programming (OOP) that refers to the bundling of data and methods that operate on that data within a single unit, which is called a class in Java. Encapsulation is a way of hiding the implementation details of a class from outside access and only exposing a public interface that can be used to interact with the class.

In Java, encapsulation is achieved by declaring the instance variables of a class as private, which means they can only be accessed within the class. To allow outside access to the instance variables, public methods called getters and setters are defined, which are used to retrieve and modify the values of the instance variables, respectively. By using getters and setters, the class can enforce its own data validation rules and ensure that its internal state remains consistent.

Example:


## Abstraction
  
  A class which is declared with the abstract keyword is known as an abstract class in Java. It can have abstract and non- 
  abstract methods (method with the body).

  Abstraction is a process of hiding the implementation details and showing only functionality to the user.
  Another way, it shows only essential things to the user and hides the internal details, for example, sending SMS where you 
  type the text and send the message. You don't know the internal processing about the message delivery.

 
