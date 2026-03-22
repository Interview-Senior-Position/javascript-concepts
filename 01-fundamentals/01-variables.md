# Variables in JavaScript

Variables are containers for storing data values. JavaScript has three ways to declare variables: `var`, `let`, and `const`.

## var (Legacy)

```javascript
var name = "John";
var age = 25;
var isActive = true;

// Redeclaration is allowed
var name = "Jane";

// Function-scoped, not block-scoped
if (true) {
  var x = 10;
}
console.log(x); // 10 - x is accessible outside block
```

## let (Block-Scoped)

```javascript
let count = 0;
count = 1; // Reassignment allowed

// Redeclaration NOT allowed in same scope
// let count = 2; // SyntaxError

// Block-scoped
if (true) {
  let y = 20;
}
// console.log(y); // ReferenceError - y not accessible
```

## const (Block-Scoped, Immutable Reference)

```javascript
const PI = 3.14159;
// PI = 3.14; // TypeError - cannot reassign

const user = { name: "John" };
user.name = "Jane"; // OK - object is mutable
// user = {}; // TypeError - cannot reassign reference

const arr = [1, 2, 3];
arr.push(4); // OK - array is mutable
```

## Variable Naming Rules

```javascript
// Valid names
let userName = "John";
let _private = "hidden";
let $element = document.querySelector("#app");
let camelCase = "preferred";

// Invalid names
// let 123abc = "invalid";   // Cannot start with number
// let my-name = "invalid";  // No hyphens
// let class = "invalid";    // Reserved keyword
```

## Variable Declaration Without Initialization

```javascript
let a;      // undefined
var b;      // undefined
// const c;  // SyntaxError - const must be initialized
```

## Temporal Dead Zone (TDZ)

```javascript
// Variables exist in TDZ until declaration
console.log(x); // ReferenceError
let x = 5;

// Unlike var which hoists
console.log(y); // undefined
var y = 5;
```

---
**←** [Index](../README.md) | [Next: Data Types →](02-data-types.md)
