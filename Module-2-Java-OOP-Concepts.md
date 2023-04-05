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
```
class Name {
 
    private int age; // Private is using to hide the data 
 
    public int getAge() { return age; } // getter
 
    public void setAge(int age)
    {
        this.age = age;
    } // setter
}
 
class Encapsulated {
    public static void main(String[] args)
    {
 
        Name n1 = new Name();
 
        n1.setAge(19);
 
        System.out.println("The age of the person is: "
                           + n1.getAge());
    }
}
```

## Abstraction
  
  A class which is declared with the abstract keyword is known as an abstract class in Java. It can have abstract and non- 
  abstract methods (method with the body).

  Abstraction is a process of hiding the implementation details and showing only functionality to the user.
  Another way, it shows only essential things to the user and hides the internal details, for example, sending SMS where you 
  type the text and send the message. You don't know the internal processing about the message delivery.

**Example:**

// Abstract class
abstract class Animal {
  // Abstract method (does not have a body)
  public abstract void animalSound();
  // Regular method
  public void sleep() {
    System.out.println("Zzz");
  }
}
```
// Subclass (inherit from Animal)
class Pig extends Animal {
  public void animalSound() {
    // The body of animalSound() is provided here
    System.out.println("The pig says: wee wee");
  }
}

class Main {
  public static void main(String[] args) {
    Pig myPig = new Pig(); // Create a Pig object
    myPig.animalSound();
    myPig.sleep();
  }
}
```
## Polymorphism

 The word polymorphism means having many forms. In simple words, we can define polymorphism as the ability of a message to be 
 displayed in more than one form. 

**Real-life Illustration:** Polymorphism

A person at the same time can have different characteristics. Like a man at the same time is a father, a husband, an employee. So the same person possesses different behavior in different situations. This is called polymorphism. 

**Types of polymorphism**

In Java polymorphism is mainly divided into two types: 

* Compile-time Polymorphism
* Runtime Polymorphism


## Inheritance

The capability of a class to derive properties and characteristics from another class is called Inheritance. Inheritance is one of the most important features of Object-Oriented Programming. 

Inheritance is a feature or a process in which, new classes are created from the existing classes. The new class created is called “derived class” or “child class” and the existing class is known as the “base class” or “parent class”. The derived class now is said to be inherited from the base class.

When we say derived class inherits the base class, it means, the derived class inherits all the properties of the base class, without changing the properties of base class and may add new features to its own. These new features in the derived class will not affect the base class. The derived class is the specialized class for the base class.

* Sub Class: The class that inherits properties from another class is called Subclass or Derived Class. 
* Super Class: The class whose properties are inherited by a subclass is called Base Class or Superclass.



 
