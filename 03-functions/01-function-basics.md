# Function Basics in JavaScript

Functions are reusable blocks of code that perform a task.

## Function Declaration

```javascript
function greet(name) {
  return `Hello, ${name}!`;
}
console.log(greet("John")); // "Hello, John!"

// Hoisted - can call before declaration
sayHi(); // Works
function sayHi() {
  console.log("Hi!");
}
```

## Function Expression

```javascript
const multiply = function(a, b) {
  return a * b;
};
console.log(multiply(3, 4)); // 12

// Not hoisted - cannot call before assignment
// myFunc(); // ReferenceError
const myFunc = function() {
  console.log("Hello");
};
```

## Function Parameters & Return

```javascript
function add(a, b) {
  return a + b;
}
console.log(add(2, 3)); // 5

// Functions without return yield undefined
function noReturn() {
  console.log("doing something");
}
console.log(noReturn()); // undefined

// Single expression with implicit return (arrow)
const subtract = (a, b) => a - b;
```

## Default Parameters

```javascript
function greet(name = "Guest") {
  return `Hello, ${name}`;
}
console.log(greet());        // "Hello, Guest"
console.log(greet("John"));  // "Hello, John"

function createUser(name, age = 18, active = true) {
  return { name, age, active };
}
```

## Rest Parameters

```javascript
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}
console.log(sum(1, 2, 3, 4, 5)); // 15

function log(first, ...rest) {
  console.log("First:", first);
  console.log("Rest:", rest);
}
log("a", "b", "c"); // First: a, Rest: ["b", "c"]
```

---
**←** [Previous: Break & Continue](../02-control-flow/03-break-continue.md) | [Index](../README.md) | [Next: Arrow Functions →](02-arrow-functions.md)
