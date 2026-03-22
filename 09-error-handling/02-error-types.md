# Error Types in JavaScript

## Built-in Error Types

```javascript
// Generic Error
throw new Error("Generic error");

// TypeError - wrong type
const obj = null;
// obj.property; // TypeError

// ReferenceError - undefined variable
// console.log(undefinedVar); // ReferenceError

// SyntaxError - invalid syntax
// eval("let x ="); // SyntaxError

// RangeError - value out of range
const arr = new Array(-1); // RangeError
```

## Creating Custom Errors

```javascript
class CustomError extends Error {
  constructor(message, code) {
    super(message);
    this.name = "CustomError";
    this.code = code;
  }
}

throw new CustomError("Failed", 500);
```

## Checking Error Type

```javascript
try {
  // ...
} catch (error) {
  if (error instanceof TypeError) {
    console.log("Type error");
  } else if (error instanceof ReferenceError) {
    console.log("Reference error");
  } else {
    console.log("Other:", error.message);
  }
}
```

## Error Properties

```javascript
try {
  throw new Error("Test");
} catch (e) {
  console.log(e.name);    // "Error"
  console.log(e.message); // "Test"
  console.log(e.stack);   // Stack trace
}
```

---
**←** [Previous: Try-Catch](01-try-catch.md) | [Index](../README.md) | [Next: this Keyword →](../10-oop/01-this-keyword.md)
