# What is Functional Programming?

* Functional programming (FP) is an approach to software development that uses pure functions to create maintainable software. In other words, building programs by applying and composing functions. 

* Functional programming harnesses language support by using functions as variables, arguments, and return values—creating elegant and clean code in the process. FP also uses immutable data and avoids concepts like shared states. This is in contrast to object-oriented programming (OOP), which uses mutable data and shared states.

* Functional programming languages focus on declarations and expressions rather than the execution of statements. Functions are also treated like first-class citizens—meaning they can pass as arguments, return from other functions, and attach to names.

* FP focuses on the results, not the process, while iterations like loop statements and conditional statements (e.g., If-Else) aren’t supported. 

* FP evolved from the lambda calculus (λ-calculus), a simple notation for functions and applications that mathematician Alonzo Church developed in the 1930s. Many programming languages and dialects use the functional paradigm, including Scheme, Common Lisp (CL), and Elixir.

## Pure Functional Programming

Purely functional programming is a subset of FP that treats all functions as deterministic mathematical or pure functions. 

In deterministic mathematical functions, the development of future states of the system does not allow any randomness. Pure functions, meanwhile, have function return values that are identical for identical arguments. The function application also has no side effects (i.e., it does not modify state variable values outside its local environment). 

A side effect occurs in a program when you insert external code into your function. This prevents the function from properly performing its task. Impure functions, in contrast, contain one or more side effects. 

To see pure functions in action, refer to the following JavaScript code:
```javascript
function updateMyAddress(newAddress) {

   const myAddress = [“ChurchSt”, “CovingtonCross”];

   myAddresses[myAddresses.length] = newAddress;

   return myAddresses;

}
```

updateMyAddress() doesn’t need any external code to accomplish its tasks. This means it’s a pure function.


## Impure Functional Programming

 **Example in JavaScript:**

```javascript
​​const myAddresses = [“ChurchSt.”, “CovingtonCross”];

function updateMyAddress(newAddress) {

  myAddresses.push(newAddress);

  return myAddresses;

}
```
updateMyAddess() is an impure function since it contains code (myAddress). This code mutates an external state, which gives updateMyAddress() some side effects.

## Advantage of Functional Programming

* **Modularity –** As previously mentioned, functional programming is highly modular. This makes the resulting code shorter and easier to read. Anyone who has tried to decipher monolithic code would appreciate the simplicity. 

* **You can implement lambda calculus in the program –** You can use this to solve complex problems. 

* **Contains many functional constructs –** These include lazy map, lazy evaluation, and lists.

* **Some programming languages support nested functions –** This significantly improves the maintainability of the code.
* **Problems are easier to pinpoint and solve –** FP’s reliance on pure functions makes debugging and unit testing easier. Pure functions also prevent confusing issues and errors from developing in the code.

* **Keeps concurrency safe –** Code is thread-safe when no two concurrent processes try to access the same data simultaneously. This bug is a race condition. Since pure functions never share a state with other sections of the program, race conditions can’t occur. 


# Core concepts of Functional Programming

Functional programming is a programming paradigm that emphasizes the use of functions to solve problems. Here are 7 core functional programming concepts:

1. **Immutability:** This means that once a value is assigned to a variable, it cannot be changed. Instead, new values are created based on the old ones. This helps to avoid side effects and makes the program easier to reason about.

1. **Pure Functions:** These are functions that do not have any side effects and always return the same output given the same input. Pure functions are easy to test and reason about because they have no hidden dependencies or state.

1. **Higher-order functions:** These are functions that take other functions as arguments or return functions as their result. Higher-order functions are a powerful tool for creating modular and reusable code.

1. **Recursion:** This is the process of solving a problem by breaking it down into smaller sub-problems, and then solving each sub-problem recursively until the original problem is solved.

1. **Lazy evaluation:** This means that expressions are only evaluated when their results are needed. This can be used to optimize code by avoiding unnecessary calculations.

1. **Pattern matching:** This is a technique for matching data structures against patterns, and then performing different actions based on the pattern. Pattern matching is a powerful tool for expressing complex logic in a concise way.

1. **Algebraic data types:** These are data types that can be constructed from other data types. They include sum types (also known as tagged unions), which allow you to create a type that can hold one of several different values, and product types, which allow you to combine multiple values into a single type. Algebraic data types provide a powerful way to model complex data structures.

## Immutability in Functional Programming

Immutability is a core concept in functional programming where once a data structure is created, its state cannot be modified. Instead of modifying the original data, a new data structure is created with the updated values.

In other words, immutability guarantees that the state of an object cannot be changed after it is created. This makes programs easier to reason about, as there are no unexpected side effects caused by changing state.

By using immutability, we can avoid problems like race conditions and unexpected side effects that can occur when multiple parts of a program are modifying the same data structures simultaneously. It also makes it easier to reason about the behavior of a program, since we can be certain that once a data structure is created, its state will not change.

Here's an example to illustrate immutability in JavaScript using the spread operator:

```javascript
const myArray = [1, 2, 3, 4, 5];

// Adding a new element to the array
const newArray = [...myArray, 6];

// Updating an element in the array
const updatedArray = [...myArray.slice(0, 2), 10, ...myArray.slice(3)];

console.log(myArray); // [1, 2, 3, 4, 5]
console.log(newArray); // [1, 2, 3, 4, 5, 6]
console.log(updatedArray); // [1, 2, 10, 4, 5]
```

In the above example, we're creating new arrays with the updated values instead of modifying the original myArray. We're using the spread operator ... to create a new array with the elements of the original array, and then adding or updating the desired elements.

This approach ensures that the original array is not modified, making the code easier to reason about and preventing unintended side effects.

## Pure Functions in Functional Programming

A pure function is a function that always returns the same output for the same input, and has no side effects. In other words, it doesn't modify any external state or data, and only depends on its input parameters. This makes pure functions very predictable and easy to reason about, which is one of the key benefits of functional programming.

Here are some examples of pure functions in JavaScript:

```javascript
// Pure function that adds two numbers
function add(a, b) {
  return a + b;
}

// Pure function that multiplies two numbers
function multiply(a, b) {
  return a * b;
}

// Pure function that concatenates two strings
function concatenate(a, b) {
  return a + b;
}

// Pure function that returns the length of an array
function arrayLength(arr) {
  return arr.length;
}

// Pure function that returns a new array with sorted values
function sortArray(arr) {
  return [...arr].sort();
}

```
In each of these examples, the function takes input parameters, performs some computation, and returns a new value based on the input parameters. None of these functions modify any external state or data, and they always return the same output for the same input.

This predictability and lack of side effects make pure functions very useful in functional programming, as they can be composed together to build more complex programs, and can be easily tested and reasoned about.

It's worth noting that pure functions can be less efficient than impure functions that modify external state, since they need to create new data structures instead of modifying existing ones. However, this trade-off is often worth it for the increased predictability and reliability that pure functions provide.

## High Order Function in Functional programming

In functional programming, a higher-order function is a function that takes one or more functions as arguments, and/or returns a function as its result. Higher-order functions are a powerful abstraction that allows for code to be written in a more declarative and reusable way.

Here are some examples of higher-order functions in JavaScript:

```javascript
// Function that takes another function as an argument
function doSomethingNTimes(n, func) {
  for (let i = 0; i < n; i++) {
    func(i);
  }
}

function printNumber(num) {
  console.log(num);
}

doSomethingNTimes(5, printNumber); // prints 0, 1, 2, 3, 4

// Function that returns another function
function createAdder(num) {
  return function adder(value) {
    return num + value;
  }
}

const addFive = createAdder(5);
console.log(addFive(10)); // prints 15

// Function that takes a function and returns a new function
function negate(func) {
  return function negated(...args) {
    return !func(...args);
  }
}

function isPositive(num) {
  return num > 0;
}

const isNegative = negate(isPositive);
console.log(isNegative(-5)); // prints true
console.log(isNegative(5)); // prints false

// Function that returns a new array with transformed values
function mapArray(arr, func) {
  const result = [];
  for (let i = 0; i < arr.length; i++) {
    result.push(func(arr[i]));
  }
  return result;
}

const numbers = [1, 2, 3, 4, 5];
const squaredNumbers = mapArray(numbers, function(num) {
  return num * num;
});
console.log(squaredNumbers); // prints [1, 4, 9, 16, 25]
```
In each of these examples, we're using higher-order functions to abstract away some of the details of the code and make it more reusable and declarative. By passing functions as arguments or returning functions as results, we can create more flexible and composable code.

Higher-order functions are a fundamental concept in functional programming, and are widely used in many JavaScript libraries and frameworks, such as React and Redux.


## Recursion in Function programming 

Recursion is a powerful technique used in functional programming to solve problems by breaking them down into smaller subproblems that are easier to solve. In a recursive function, the function calls itself with a smaller input until a base case is reached where the function returns a value without calling itself.

Here are some examples of recursive functions in JavaScript:

```javascript
// Function that calculates the factorial of a number
function factorial(n) {
  if (n === 0) {
    return 1;
  } else {
    return n * factorial(n - 1);
  }
}

console.log(factorial(5)); // prints 120

// Function that calculates the nth number in the Fibonacci sequence
function fibonacci(n) {
  if (n === 0 || n === 1) {
    return n;
  } else {
    return fibonacci(n - 1) + fibonacci(n - 2);
  }
}

console.log(fibonacci(6)); // prints 8

// Function that flattens an array of nested arrays
function flattenArray(arr) {
  let flattened = [];
  for (let i = 0; i < arr.length; i++) {
    if (Array.isArray(arr[i])) {
      flattened = flattened.concat(flattenArray(arr[i]));
    } else {
      flattened.push(arr[i]);
    }
  }
  return flattened;
}

const nestedArray = [1, [2, [3, 4], 5], 6];
console.log(flattenArray(nestedArray)); // prints [1, 2, 3, 4, 5, 6]
```

In each of these examples, we're using recursion to break down a complex problem into smaller subproblems that are easier to solve. The factorial function calculates the factorial of a number by recursively multiplying the number by the factorial of the number minus one. The fibonacci function calculates the nth number in the Fibonacci sequence by recursively adding the two previous numbers in the sequence. The flattenArray function flattens an array of nested arrays by recursively calling itself on any nested arrays and concatenating the flattened results.

Recursion is a powerful technique in functional programming that allows for elegant and concise solutions to complex problems, but it can also be easy to create infinite loops if the base case is not properly defined. Therefore, it's important to carefully define the base case and make sure that the function eventually reaches it.

## Lazy Evolution in Functional Programming

Lazy evaluation is a technique used in functional programming to delay the evaluation of expressions until their values are actually needed. This can help reduce the amount of work done by a program and improve its efficiency.

In lazy evaluation, expressions are not evaluated until their values are needed by other parts of the program. This is in contrast to strict evaluation, where expressions are evaluated as soon as they are defined. In lazy evaluation, expressions are only evaluated when their results are required to perform some operation, such as printing to the console or returning a value.

Here's an example of lazy evaluation in JavaScript:

```javascript
function lazyAdd(a, b) {
  return function() {
    console.log("Adding " + a + " and " + b);
    return a + b;
  }
}

const x = lazyAdd(2, 3); // no addition is performed yet
console.log(x()); // performs the addition and prints "Adding 2 and 3", then returns 5
```
In this example, the lazyAdd function returns a closure that performs the addition only when the closure is called. The x variable holds the closure returned by lazyAdd, but the addition is not performed until x() is called. When x() is called, the closure logs a message to the console and returns the result of the addition.

Lazy evaluation can be useful for optimizing performance in functional programs, especially when dealing with large data sets or expensive computations. By delaying the evaluation of expressions until they are actually needed, the program can avoid doing unnecessary work and save resources. However, lazy evaluation can also make programs more difficult to reason about and debug, so it should be used judiciously.

## Pattern Matching in Functional Programming

Pattern matching is a technique used in functional programming to test whether a given value matches a specific pattern and to destructure and extract values from that pattern. It is often used in conjunction with pattern matching in algebraic data types, such as sum types and product types.

In functional programming languages that support pattern matching, it is typically implemented through a match or case expression that takes a value and a series of patterns to test against. If a pattern matches the value, the corresponding expression is evaluated and its result is returned.

Here's an example of pattern matching in JavaScript using an object with properties:

```javascript
function matchPerson(person) {
  switch(person) {
    case { name: 'Alice', age: 28 }:
      console.log('Matched Alice');
      break;
    case { name: 'Bob', age: 35 }:
      console.log('Matched Bob');
      break;
    case { name: 'Charlie', age: 42 }:
      console.log('Matched Charlie');
      break;
    default:
      console.log('No match found');
  }
}
```
matchPerson({ name: 'Bob', age: 35 }); // prints 'Matched Bob'
In this example, the matchPerson function takes an object representing a person and uses a switch statement to test whether the object matches one of the predefined patterns. If a match is found, a corresponding message is logged to the console.

Pattern matching can also be used to destructure objects and arrays and extract values from them. Here's an example of destructuring an object with pattern matching in JavaScript:

```javascript
function matchPerson({ name, age }) {
  console.log(`Name: ${name}, Age: ${age}`);
}

matchPerson({ name: 'Alice', age: 28 }); // prints 'Name: Alice, Age: 28'
```
In this example, the matchPerson function takes an object representing a person and uses pattern matching to extract the name and age properties and log them to the console.

Pattern matching is a powerful tool in functional programming that allows for concise and expressive code. By matching values against specific patterns and destructuring them to extract values, programmers can write more declarative and readable code.


## Algebraic Data Types in Functional Programming

Algebraic Data Types (ADTs) are a fundamental concept in functional programming that allows developers to define and work with complex data structures. ADTs are typically classified into two categories: sum types and product types.

Sum types, also known as union types, are a type that can hold one of several alternative values. This is achieved by defining a new type that can be one of several predefined alternatives. Here's an example of a sum type in JavaScript:

```javascript
// Define a sum type for a shape
type Shape = { kind: 'circle', radius: number }
           | { kind: 'rectangle', width: number, height: number }
           | { kind: 'triangle', base: number, height: number };

// Define a function that computes the area of a shape
function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius * shape.radius;
    case 'rectangle':
      return shape.width * shape.height;
    case 'triangle':
      return 0.5 * shape.base * shape.height;
  }
}
```
In this example, we define a Shape sum type that can be one of three alternatives: circle, rectangle, or triangle. Each alternative has its own set of fields that describe the shape. We then define a function that computes the area of a shape by pattern matching on the kind field of the shape and performing the appropriate calculation.

Product types, on the other hand, are a type that combines several values into a single value. This is achieved by defining a new type that is a tuple or record of several other types. Here's an example of a product type in JavaScript:

```javascript
// Define a product type for a point in 2D space
type Point = { x: number, y: number };

// Define a function that computes the distance between two points
function distance(p1: Point, p2: Point): number {
  const dx = p1.x - p2.x;
  const dy = p1.y - p2.y;
  return Math.sqrt(dx * dx + dy * dy);
}
```
In this example, we define a Point product type that consists of two numeric fields: x and y. We then define a function that computes the Euclidean distance between two points by subtracting their coordinates and applying the Pythagorean theorem.

Algebraic Data Types are a powerful and expressive tool in functional programming that allows for complex data structures to be defined and manipulated in a type-safe and composable way. By combining sum and product types, functional programmers can create highly modular and extensible code that is easy to reason about and maintain.
