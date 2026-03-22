# Callbacks in Asynchronous JavaScript

Callbacks are functions passed to other functions to be executed later.

## Synchronous vs Asynchronous

```javascript
// Synchronous - blocks until complete
function syncAdd(a, b) {
  return a + b;
}
const result = syncAdd(1, 2);

// Asynchronous - continues execution
function asyncAdd(a, b, callback) {
  setTimeout(() => {
    callback(a + b);
  }, 1000);
}
asyncAdd(1, 2, (sum) => console.log(sum));
console.log("This runs first");
```

## Common Async Patterns

```javascript
// setTimeout / setInterval
setTimeout(() => console.log("After 1s"), 1000);
const id = setInterval(() => console.log("Tick"), 500);
clearInterval(id);

// Event listeners
button.addEventListener("click", (e) => {
  console.log("Clicked", e);
});

// Read file (Node.js style)
fs.readFile("file.txt", (err, data) => {
  if (err) throw err;
  console.log(data);
});
```

## Callback Hell

```javascript
// Nested callbacks - hard to read
getUser(1, (user) => {
  getOrders(user.id, (orders) => {
    getOrderDetails(orders[0].id, (details) => {
      console.log(details);
    });
  });
});
```

## Error-First Callbacks

```javascript
function asyncOperation(callback) {
  // Simulate async work
  const success = Math.random() > 0.5;
  if (success) {
    callback(null, { data: "result" });
  } else {
    callback(new Error("Something failed"));
  }
}

asyncOperation((err, result) => {
  if (err) {
    console.error(err);
    return;
  }
  console.log(result);
});
```

---
**←** [Previous: Optional Chaining & Nullish](../07-es6-features/06-optional-chaining-nullish.md) | [Index](../README.md) | [Next: Promises →](02-promises.md)
