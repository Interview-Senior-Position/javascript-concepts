# Try-Catch-Finally in JavaScript

Error handling for graceful failure management.

## Basic try-catch

```javascript
try {
  // Code that might throw
  throw new Error("Something went wrong");
} catch (error) {
  console.error(error.message);
}

// Execution continues after catch
console.log("Still running");
```

## try-catch-finally

```javascript
try {
  dangerousOperation();
} catch (error) {
  console.error("Caught:", error);
} finally {
  // Always runs - for cleanup
  closeConnection();
  console.log("Cleanup done");
}
```

## throw Statement

```javascript
function divide(a, b) {
  if (b === 0) {
    throw new Error("Division by zero");
  }
  return a / b;
}

try {
  divide(10, 0);
} catch (e) {
  console.error(e.message); // "Division by zero"
}
```

## Throwing Custom Errors

```javascript
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

throw new ValidationError("Invalid email", "email");
```

## Try-Catch and Async

```javascript
// try-catch with async/await
async function fetchData() {
  try {
    const res = await fetch("/api/data");
    const data = await res.json();
    return data;
  } catch (error) {
    console.error("Fetch failed:", error);
  }
}

// try-catch does NOT catch errors in Promise without await
try {
  fetch("/api/data").then((res) => res.json()); // Errors here NOT caught
} catch (e) {
  // Won't catch Promise rejection
}
```

---
**←** [Previous: Event Loop](../08-asynchronous/04-event-loop.md) | [Index](../README.md) | [Next: Error Types →](02-error-types.md)
