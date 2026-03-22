# Parameters & Arguments in JavaScript

Parameters are the names in the function definition; arguments are the values passed when calling.

## Parameters vs Arguments

```javascript
function greet(name, greeting) {
  // name, greeting are parameters
  return `${greeting}, ${name}!`;
}
greet("John", "Hello"); // "John", "Hello" are arguments
```

## Default Parameters

```javascript
function power(base, exponent = 2) {
  return base ** exponent;
}
console.log(power(5));    // 25 (5^2)
console.log(power(5, 3)); // 125 (5^3)

// Default with destructuring
function createUser({ name = "Anonymous", age = 0 } = {}) {
  return { name, age };
}
```

## Rest Parameters

```javascript
function sum(a, b, ...rest) {
  let total = a + b;
  for (const n of rest) {
    total += n;
  }
  return total;
}
console.log(sum(1, 2, 3, 4, 5)); // 15

// Rest must be last parameter
// function invalid(a, ...rest, b) {} // SyntaxError
```

## arguments Object (Legacy)

```javascript
function legacySum() {
  let total = 0;
  for (let i = 0; i < arguments.length; i++) {
    total += arguments[i];
  }
  return total;
}
console.log(legacySum(1, 2, 3)); // 6

// arguments is array-like, not array
function example() {
  console.log(arguments.length);
  const arr = Array.from(arguments); // Convert to array
}
```

## Parameter Destructuring

```javascript
function printUser({ name, age }) {
  console.log(`${name} is ${age}`);
}
printUser({ name: "John", age: 30 });

function coords([x, y]) {
  console.log(x, y);
}
coords([10, 20]);
```

---
**←** [Previous: Arrow Functions](02-arrow-functions.md) | [Index](../README.md) | [Next: Callbacks & Higher-Order →](04-callbacks-higher-order.md)
