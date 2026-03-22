# IIFE - Immediately Invoked Function Expression

A function that runs as soon as it's defined. Used for creating private scope.

## Basic Syntax

```javascript
(function() {
  console.log("Runs immediately");
})();

// With arrow (less common)
(() => {
  console.log("IIFE with arrow");
})();

// With leading semicolon to avoid issues
;(function() {
  console.log("Safe IIFE");
})();
```

## With Parameters

```javascript
(function(name) {
  console.log("Hello, " + name);
})("John");
```

## Creating Private Scope

```javascript
const counter = (function() {
  let count = 0;  // Private
  
  return {
    increment() {
      return ++count;
    },
    getCount() {
      return count;
    }
  };
})();

counter.increment();
counter.getCount(); // 1
// count is not accessible
```

## Avoiding Global Pollution

```javascript
(function() {
  const helper = function() { /* ... */ };
  const temp = "temporary";
  // helper and temp don't leak to global
})();
```

---
**←** [Previous: Strict Mode](05-strict-mode.md) | [Index](../README.md) | [Next: Regular Expressions →](../12-other/01-regular-expressions.md)
