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



