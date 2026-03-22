# Hoisting in JavaScript

Hoisting is the behavior where variable and function declarations are moved to the top of their scope during compilation.

## Function Hoisting

```javascript
// Function declarations are fully hoisted
greet(); // "Hello!" - works before declaration

function greet() {
  console.log("Hello!");
}

// Function expressions are NOT hoisted
// sayHi(); // TypeError: sayHi is not a function
var sayHi = function() {
  console.log("Hi!");
};
```

## Variable Hoisting (var)

```javascript
console.log(x); // undefined (not ReferenceError)
var x = 5;
console.log(x); // 5

// Equivalent to:
// var x;
// console.log(x);
// x = 5;
// console.log(x);
```

## let and const - Temporal Dead Zone

```javascript
// let and const are hoisted but not initialized
console.log(y); // ReferenceError - Temporal Dead Zone
let y = 10;

console.log(z); // ReferenceError
const z = 20;

// TDZ ends when declaration is reached
let a = 1;
{
  console.log(a); // ReferenceError - a is in TDZ in this block
  let a = 2;
}
```

## Best Practices

```javascript
// 1. Declare variables at the top of scope
let total = 0;
let count = 0;

// 2. Use let/const instead of var
const PI = 3.14;
let counter = 0;

// 3. Declare functions before use (or use function declarations)
function calculate() {
  return 42;
}
```

---
**←** [Previous: Scope](01-scope.md) | [Index](../README.md) | [Next: Array Basics →](../05-arrays/01-array-basics.md)
