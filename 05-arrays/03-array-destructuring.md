# Array Destructuring in JavaScript

Destructuring extracts values from arrays into variables.

## Basic Destructuring

```javascript
const arr = [1, 2, 3];

const [a, b, c] = arr;
console.log(a, b, c); // 1 2 3

// Skip elements
const [first, , third] = arr;
console.log(first, third); // 1 3

// Rest pattern
const [x, ...rest] = arr;
console.log(x, rest); // 1 [2, 3]
```

## Default Values

```javascript
const arr = [1, 2];

const [a, b, c = 10] = arr;
console.log(a, b, c); // 1 2 10

const [x = 1, y = 2] = []; // Empty array
console.log(x, y); // 1 2
```

## Swap Variables

```javascript
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b); // 2 1
```

## Nested Destructuring

```javascript
const arr = [1, [2, 3], 4];
const [a, [b, c], d] = arr;
console.log(a, b, c, d); // 1 2 3 4
```

## Function Return Values

```javascript
function getCoords() {
  return [10, 20];
}
const [x, y] = getCoords();
console.log(x, y); // 10 20
```

## With Iterables

```javascript
const [first, second] = "Hi";
console.log(first, second); // "H" "i"

const [a, b] = new Set([1, 2]);
console.log(a, b); // 1 2
```

---
**←** [Previous: Array Methods](02-array-methods.md) | [Index](../README.md) | [Next: Object Basics →](../06-objects/01-object-basics.md)
