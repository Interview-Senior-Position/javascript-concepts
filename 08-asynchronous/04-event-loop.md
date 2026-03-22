# Event Loop in JavaScript

JavaScript uses a single-threaded event loop for concurrency.

## Call Stack

```javascript
function first() {
  console.log("First");
  second();
}
function second() {
  console.log("Second");
}
first(); // Call stack: first -> second -> console.log
```

## How It Works

1. **Call Stack** - Executes synchronous code
2. **Web APIs / Node APIs** - Handle async operations (setTimeout, fetch)
3. **Task Queue (Macrotask)** - Callbacks from setTimeout, setImmediate, I/O
4. **Microtask Queue** - Promises, queueMicrotask, MutationObserver
5. **Event Loop** - When stack is empty, run microtasks first, then one macrotask

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
// Output: 1, 4, 3, 2
```

## Microtasks vs Macrotasks

```javascript
// Microtasks run before next macrotask
setTimeout(() => console.log("macrotask"));
Promise.resolve().then(() => console.log("microtask"));
// microtask, macrotask
```

## queueMicrotask

```javascript
queueMicrotask(() => {
  console.log("Runs before next macrotask");
});
```

---
**←** [Previous: Async/Await](03-async-await.md) | [Index](../README.md) | [Next: Try-Catch →](../09-error-handling/01-try-catch.md)
