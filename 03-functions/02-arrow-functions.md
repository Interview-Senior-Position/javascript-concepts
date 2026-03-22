# Arrow Functions in JavaScript

Arrow functions provide a concise syntax for writing functions (ES6+).

## Basic Syntax

```javascript
// Traditional function
function add(a, b) {
  return a + b;
}

// Arrow function equivalent
const addArrow = (a, b) => {
  return a + b;
};

// Implicit return (single expression)
const addShort = (a, b) => a + b;

// Single parameter - parentheses optional
const double = x => x * 2;

// No parameters - parentheses required
const greet = () => "Hello!";

// Returning object - wrap in parentheses
const createUser = (name) => ({ name, id: 1 });
```

## Arrow Functions vs Regular Functions

```javascript
// 1. No 'this' binding - inherits from enclosing scope
const obj = {
  name: "John",
  regular: function() {
    console.log(this.name); // "John"
  },
  arrow: () => {
    console.log(this.name); // undefined (or outer this)
  }
};

// 2. No arguments object
const fn = () => {
  // console.log(arguments); // ReferenceError
};
const regularFn = function() {
  console.log(arguments); // Works
};

// 3. Cannot be used as constructors
const Arrow = () => {};
// new Arrow(); // TypeError

// 4. No prototype property
console.log(Arrow.prototype); // undefined
```

## Use Cases

```javascript
// Callbacks - clean syntax
const numbers = [1, 2, 3];
numbers.map(n => n * 2);        // [2, 4, 6]
numbers.filter(n => n > 1);     // [2, 3]
numbers.reduce((acc, n) => acc + n, 0); // 6

// Event handlers
button.addEventListener("click", () => console.log("Clicked"));

// Promise chains
fetch("/api/data")
  .then(res => res.json())
  .then(data => console.log(data));
```

---
**←** [Previous: Function Basics](01-function-basics.md) | [Index](../README.md) | [Next: Parameters & Arguments →](03-parameters-arguments.md)
