# Closures in JavaScript

A closure is a function that retains access to variables from its outer (enclosing) scope, even after the outer function has returned.

## Basic Closure

```javascript
function outer() {
  const count = 0;
  
  function inner() {
    console.log(count);  // Accesses outer's count
  }
  return inner;
}

const fn = outer();
fn(); // 0 - inner "closes over" count
```

## Closure with State

```javascript
function createCounter() {
  let count = 0;
  
  return {
    increment() {
      return ++count;
    },
    getCount() {
      return count;
    }
  };
}

const counter = createCounter();
counter.increment(); // 1
counter.increment(); // 2
console.log(counter.getCount()); // 2
// count is private - only accessible via returned methods
```

## Common Pitfall: Loop + Closure

```javascript
// Wrong - all log same value
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 3, 3, 3

// Fix with let (block scope)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 0, 1, 2

// Fix with IIFE
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(() => console.log(j), 100);
  })(i);
}
```

## Use Cases

```javascript
// Data privacy
function createSecret(secret) {
  return {
    getSecret() {
      return secret;
    }
  };
}

// Partial application
function multiply(a) {
  return function(b) {
    return a * b;
  };
}
const double = multiply(2);
double(5); // 10
```

---
**←** [Previous: Inheritance](../10-oop/04-inheritance.md) | [Index](../README.md) | [Next: Map & Set →](02-map-set.md)
