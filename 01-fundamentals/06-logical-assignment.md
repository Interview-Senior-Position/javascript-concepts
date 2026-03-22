# Logical Assignment Operators (ES2021)

Combine logical operations with assignment.

## OR Assignment (||=)

Assigns only if current value is falsy.

```javascript
let a = 0;
a ||= 10;  // a was 0 (falsy), so assign 10
console.log(a); // 10

let b = 5;
b ||= 10;  // b was 5 (truthy), no change
console.log(b); // 5

// Equivalent to: x = x || y
```

## AND Assignment (&&=)

Assigns only if current value is truthy.

```javascript
let a = 5;
a &&= 10;  // a was truthy, assign 10
console.log(a); // 10

let b = 0;
b &&= 10;  // b was falsy, no change
console.log(b); // 0

// Equivalent to: x = x && y
```

## Nullish Assignment (??=)

Assigns only if current value is null or undefined.

```javascript
let a = null;
a ??= "default";
console.log(a); // "default"

let b = 0;
b ??= 10;  // 0 is not nullish, no change
console.log(b); // 0

// Equivalent to: x = x ?? y
```

## Use Cases

```javascript
// Default values for objects
const config = {};
config.timeout ??= 5000;

// Lazy initialization
let cache;
cache ??= computeExpensiveValue();
```

---
**←** [Previous: Comments](05-comments.md) | [Index](../README.md) | [Next: Conditionals →](../02-control-flow/01-conditionals.md)
