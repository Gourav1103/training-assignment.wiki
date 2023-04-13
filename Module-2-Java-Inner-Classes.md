## Inner classes

An inner class is a class that is defined within another class. There are four types of inner classes:

**Non-static nested class (also called inner class):** This is a class that is defined inside another class, without the static keyword. It can access all members (fields and methods) of the enclosing class, including private ones. It is commonly used to logically group classes and improve encapsulation.

```java
public class OuterClass {
    private int x;

    public class InnerClass {
        public void doSomething() {
            x = 5; // Inner class can access outer class's field
        }
    }
}
```

**Static nested class:** This is a class that is defined inside another class, with the static keyword. It cannot access the non-static members of the enclosing class directly, but can access them through an object reference. It is commonly used for logical grouping of classes and to improve encapsulation.

```java
public class OuterClass {
    private static int x;

    public static class NestedClass {
        public void doSomething() {
            x = 5; // Nested class can access outer class's static field
        }
    }
}
```

**Local class:** This is a class that is defined inside a block of code, such as a method or a loop. It can access the final or effectively final variables of the enclosing block. It is commonly used for small and simple tasks.

```java
public class OuterClass {
    public void doSomething() {
        int x = 5; // Local variable
        class LocalClass {
            public void doSomethingElse() {
                System.out.println(x); // Local class can access local variable
            }
        }
        LocalClass local = new LocalClass();
        local.doSomethingElse();
    }
}
```

**Anonymous class:** This is a class that is defined without a name, typically as a subclass of an existing class or implementation of an interface. It can access the members of the enclosing class or method. It is commonly used for event handling and other tasks that require a single-use implementation.

```java
public class OuterClass {
    public void doSomething() {
        Runnable r = new Runnable() {
            public void run() {
                System.out.println("Anonymous class running");
            }
        };
        r.run();
    }
}
```
Inner classes provide a way to group related classes together and improve encapsulation, as well as implement some advanced programming techniques, such as closures and event handling.