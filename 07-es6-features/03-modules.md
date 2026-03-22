# ES Modules in JavaScript

ES Modules provide a standardized way to organize and share code.

## Exporting

```javascript
// Named exports
export const PI = 3.14159;
export function add(a, b) {
  return a + b;
}
export class User {
  constructor(name) {
    this.name = name;
  }
}

// Export at end of file
const secret = "hidden";
export { secret };

// Rename on export
export { add as sum };
```

## Default Export

```javascript
// One default per module
export default function greet(name) {
  return `Hello, ${name}!`;
}

// Or
const greet = (name) => `Hello, ${name}!`;
export default greet;

// Default with named
export default class App {}
export const version = "1.0";
```

## Importing

```javascript
// Named imports
import { add, PI } from "./math.js";

// Rename on import
import { add as sum } from "./math.js";

// Import all
import * as math from "./math.js";
math.add(1, 2);
math.PI;

// Default import
import greet from "./greet.js";

// Mixed
import greet, { version } from "./app.js";
```

## Dynamic Import

```javascript
// Load module on demand
async function loadModule() {
  const module = await import("./dynamic.js");
  module.doSomething();
}

// With .then
import("./dynamic.js").then((module) => {
  module.default();
});
```

## Re-exporting

```javascript
// Re-export from another module
export { add, subtract } from "./math.js";
export * from "./utils.js";
export { default } from "./main.js";
```

---
**←** [Previous: Spread & Rest](02-spread-rest.md) | [Index](../README.md) | [Next: Classes →](04-classes.md)
