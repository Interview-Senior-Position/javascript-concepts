# Strict Mode in JavaScript

Strict mode enables a stricter variant of JavaScript that catches common mistakes.

## Enabling Strict Mode

```javascript
"use strict";

// Or for a single function
function strictFunc() {
  "use strict";
  // ...
}
```

## Changes in Strict Mode

```javascript
"use strict";

// 1. No undeclared variables
// x = 10;  // ReferenceError

// 2. No assignment to read-only
// undefined = 5;  // TypeError
// NaN = 1;       // TypeError

// 3. No deleting variables
// var x = 1;
// delete x;  // SyntaxError

// 4. No duplicate parameters
// function fn(a, a) {}  // SyntaxError

// 5. this in simple calls is undefined
function test() {
  console.log(this);  // undefined (not global)
}
test();

// 6. Octal literals disallowed
// var n = 010;  // SyntaxError
```

## Benefits

- Prevents accidental globals
- Makes impossible operations throw
- Improves optimization
- Prepares for future ECMAScript

---
**←** [Previous: Proxy & Reflect](04-proxy-reflect.md) | [Index](../README.md) | [Next: IIFE →](06-iife.md)
