# Spread & Rest Operators in JavaScript

Both use `...` but in different contexts.

## Spread Operator

Expands iterables into individual elements.

```javascript
// Array spread
const arr1 = [1, 2, 3];
const arr2 = [...arr1, 4, 5];
console.log(arr2); // [1, 2, 3, 4, 5]

// Copy array (shallow)
const copy = [...arr1];

// String to array
const chars = [..."hello"];
console.log(chars); // ["h", "e", "l", "l", "o"]

// Object spread (shallow copy)
const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 };
console.log(obj2); // { a: 1, b: 2, c: 3 }

// Merge objects (later overrides)
const merged = { ...{ a: 1 }, ...{ a: 2, b: 3 } };
console.log(merged); // { a: 2, b: 3 }

// Function arguments
Math.max(...[1, 5, 3]); // 5
```

## Rest Operator

Collects multiple elements into an array/object.

```javascript
// Rest in parameters
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}
sum(1, 2, 3, 4); // 10

// Rest in array destructuring
const [first, ...rest] = [1, 2, 3, 4];
console.log(first, rest); // 1 [2, 3, 4]

// Rest in object destructuring
const { a, ...others } = { a: 1, b: 2, c: 3 };
console.log(a, others); // 1 { b: 2, c: 3 }
```

## Common Patterns

```javascript
// Remove property from object
const { password, ...user } = userWithPassword;

// Clone and add
const newUser = { ...user, id: Date.now() };

// Convert arguments to array
function oldStyle() {
  const args = [...arguments];
}
```

---
**←** [Previous: Template Literals](01-template-literals.md) | [Index](../README.md) | [Next: Modules →](03-modules.md)
