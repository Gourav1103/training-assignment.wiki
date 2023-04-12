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
```java
class Main{
 int price=100; //variable
}
```

**Create an Object**

In Java, an object is created from a class. We have already created the class named Main, so now we can use this to create objects.

To create an object of Main, specify the class name, followed by the object name, and use the keyword new:
```java
class Main{

 int price 100;

   public static void main(String args[]){

    Main main=new Main(); //object of class Main

 }

}
```

**Multiple Objects**

You can create multiple objects of one class:
```java
class Main{

 int price = 100;

  public static void main(String args[]){

  Main main1=new Main();

  Main main2=new Main();

  Main main3=new Main();

  Main main4=new Main();

 }
}
```

## Encapsulation

Encapsulation is a fundamental concept in object-oriented programming (OOP) that refers to the bundling of data and methods that operate on that data within a single unit, which is called a class in Java. Encapsulation is a way of hiding the implementation details of a class from outside access and only exposing a public interface that can be used to interact with the class.

In Java, encapsulation is achieved by declaring the instance variables of a class as private, which means they can only be accessed within the class. To allow outside access to the instance variables, public methods called getters and setters are defined, which are used to retrieve and modify the values of the instance variables, respectively. By using getters and setters, the class can enforce its own data validation rules and ensure that its internal state remains consistent.

Example:
```java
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
```java
// Abstract class
abstract class Animal {
  // Abstract method (does not have a body)
  public abstract void animalSound();
  // Regular method
  public void sleep() {
    System.out.println("Zzz");
  }
}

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


### Compile-time polymorphism
 **Method Overloading:**
   Method Overloading: When there are multiple functions with the same name but different parameters then these functions are 
   said to be overloaded. Functions can be overloaded by changes in the number of arguments or/and a change in the type of 
   arguments.

**Example:**
```java
  // Class 1
  // Helper class
class Helper {
 
    // Method with 2 integer parameters
    static int Multiply(int a, int b)
    {
 
        // Returns product of integer numbers
        return a * b;
    }
 
    // Method 2
    // With same name but with 2 double parameters
    static double Multiply(double a, double b)
    {
 
        // Returns product of double numbers
        return a * b;
    }
}
 
// Class 2
// Main class
class Main {
 
    // Main driver method
    public static void main(String[] args)
    {
 
        // Calling method by passing
        // input as in arguments
        System.out.println(Helper.Multiply(2, 4));
        System.out.println(Helper.Multiply(5.5, 6.3));
    }
}

```   

**Output:**
```
8
34.65
```

### Runtime- Polymorphism

It is also known as Dynamic Method Dispatch. It is a process in which a function call to the overridden method is resolved at Runtime. This type of polymorphism is achieved by Method Overriding. 
Method overriding, on the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.

**Example:**
```java
/ Class 1
// Helper class
class Parent {
 
    // Method of parent class
    void Print()
    {
 
        // Print statement
        System.out.println("parent class");
    }
}
 
// Class 2
// Helper class
class subclass1 extends Parent {
 
    // Method
    void Print() { System.out.println("subclass1"); }
}
 
// Class 3
// Helper class
class subclass2 extends Parent {
 
    // Method
    void Print()
    {
 
        // Print statement
        System.out.println("subclass2");
    }
}
 
// Class 4
// Main class
class Main {
 
    // Main driver method
    public static void main(String[] args)
    {
 
        // Creating object of class 1
        Parent a;
 
        // Now we will be calling print methods
        // inside main() method
 
        a = new subclass1();
        a.Print();
 
        a = new subclass2();
        a.Print();
    }
}
```

**Output:**
```
subclass1
subclass2
```
## Inheritance

The capability of a class to derive properties and characteristics from another class is called Inheritance. Inheritance is one of the most important features of Object-Oriented Programming. 

Inheritance is a feature or a process in which, new classes are created from the existing classes. The new class created is called “derived class” or “child class” and the existing class is known as the “base class” or “parent class”. The derived class now is said to be inherited from the base class.

When we say derived class inherits the base class, it means, the derived class inherits all the properties of the base class, without changing the properties of base class and may add new features to its own. These new features in the derived class will not affect the base class. The derived class is the specialized class for the base class.

* Sub Class: The class that inherits properties from another class is called Subclass or Derived Class. 
* Super Class: The class whose properties are inherited by a subclass is called Base Class or Superclass.

## Types of inheritance

### Single Inheritance

In single inheritance, subclasses inherit the features of one superclass. In the image below, class A serves as a base class for the derived class B.

  ![image](https://user-images.githubusercontent.com/98448110/231381269-180544cc-d9eb-41dc-afcd-059e592c34cd.png)

### Multilevel Inheritance

In Multilevel Inheritance, a derived class will be inheriting a base class, and as well as the derived class also acts as the base class for other classes. In the below image, class A serves as a base class for the derived class B, which in turn serves as a base class for the derived class C. In Java, a class cannot directly access the grandparent’s members. 

  ![image](https://user-images.githubusercontent.com/98448110/231381529-59aecf53-a723-44fb-b6f7-5a032b87f961.png)

### Hierarchical Inheritance

In Hierarchical Inheritance, one class serves as a superclass (base class) for more than one subclass. In the below image, class A serves as a base class for the derived classes B, C, and D.

   ![image](https://user-images.githubusercontent.com/98448110/231381733-8677bbed-289b-4e9c-bb99-7e2a36b05721.png)

### Multiple Inheritance (Through Interfaces)

 In Multiple inheritances, one class can have more than one superclass and inherit features from all parent classes. Please note that Java does not support multiple inheritances with classes. In java, we can achieve multiple inheritances only through Interfaces. In the image below, Class C is derived from interfaces A and B.

   ![image](https://user-images.githubusercontent.com/98448110/231382159-1421b860-beb2-4d81-8433-7ed23a16343a.png)

### Hybrid Inheritance(Through Interfaces)

It is a mix of two or more of the above types of inheritance. Since java doesn’t support multiple inheritances with classes, hybrid inheritance is also not possible with classes. In java, we can achieve hybrid inheritance only through Interface.

![image](https://user-images.githubusercontent.com/98448110/231382751-2cc0f45e-270c-4e20-b9d1-657bd262d8ab.png)
