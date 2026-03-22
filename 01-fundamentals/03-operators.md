# Operators in JavaScript

Operators perform operations on values and variables.

## Arithmetic Operators

```javascript
let a = 10, b = 3;

console.log(a + b);  // 13 - Addition
console.log(a - b);  // 7  - Subtraction
console.log(a * b);  // 30 - Multiplication
console.log(a / b);  // 3.333...
console.log(a % b);  // 1  - Modulus (remainder)
console.log(a ** b); // 1000 - Exponentiation

// Increment/Decrement
let x = 5;
console.log(x++);  // 5 (post-increment, returns then adds)
console.log(x);    // 6
console.log(++x);  // 7 (pre-increment)
```

## Assignment Operators

```javascript
let n = 10;
n += 5;   // n = n + 5  => 15
n -= 3;   // n = 15 - 3 => 12
n *= 2;   // n = 12 * 2 => 24
n /= 4;   // n = 24 / 4 => 6
n %= 4;   // n = 6 % 4  => 2
n **= 3;  // n = 2 ** 3 => 8
```

## Comparison Operators

```javascript
console.log(5 == "5");   // true (loose equality, type coercion)
console.log(5 === "5");  // false (strict equality)
console.log(5 != "5");   // false
console.log(5 !== "5");  // true

console.log(5 > 3);   // true
console.log(5 < 3);   // false
console.log(5 >= 5);  // true
console.log(5 <= 4);  // false
```

## Logical Operators

```javascript
// AND - returns first falsy or last value
console.log(true && true);   // true
console.log(true && false);  // false
console.log(1 && 2);         // 2
console.log(0 && 2);         // 0

// OR - returns first truthy or last value
console.log(false || true);  // true
console.log(0 || "default"); // "default"
console.log(1 || 2);         // 1

// NOT
console.log(!true);   // false
console.log(!0);      // true
console.log(!!"hi");  // true (double NOT for boolean conversion)
```

## Nullish Coalescing (??)

```javascript
// Returns right side only for null or undefined
console.log(null ?? "default");    // "default"
console.log(undefined ?? "default"); // "default"
console.log(0 ?? "default");       // 0 (0 is not nullish)
console.log("" ?? "default");      // "" (empty string is not nullish)
```

## Optional Chaining (?.)

```javascript
const user = { name: "John", address: { city: "NYC" } };
console.log(user?.address?.city);  // "NYC"
console.log(user?.phone?.number);  // undefined (no error)

const arr = [1, 2, 3];
console.log(arr?.[0]);  // 1
```

## Ternary Operator

```javascript
let age = 18;
let status = age >= 18 ? "adult" : "minor";
console.log(status); // "adult"
```

## Type Operators

```javascript
console.log(typeof 42);        // "number"
console.log("hi" instanceof String);  // false (primitive)
console.log([] instanceof Array);    // true
console.log({} instanceof Object);    // true
```

## Bitwise Operators

```javascript
console.log(5 & 1);   // 1  - AND
console.log(5 | 1);   // 5  - OR
console.log(5 ^ 1);   // 4  - XOR
console.log(~5);      // -6 - NOT
console.log(5 << 1);  // 10 - Left shift
console.log(5 >> 1);  // 2  - Right shift
```

---
**←** [Previous: Data Types](02-data-types.md) | [Index](../README.md) | [Next: Type Conversion →](04-type-conversion.md)
