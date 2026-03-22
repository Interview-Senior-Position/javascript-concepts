# Promises in JavaScript

Promises represent the eventual completion or failure of an async operation.

## Creating Promises

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Success!");
    // reject(new Error("Failed"));
  }, 1000);
});
```

## Consuming Promises

```javascript
promise
  .then((value) => console.log(value))
  .catch((err) => console.error(err))
  .finally(() => console.log("Done"));

// Chaining
fetch("/api/user")
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((err) => console.error(err));
```

## Promise Methods

```javascript
// Promise.resolve / reject
Promise.resolve(42).then(console.log);
Promise.reject(new Error("Oops")).catch(console.error);

// Promise.all - all must resolve
Promise.all([promise1, promise2, promise3])
  .then(([r1, r2, r3]) => console.log(r1, r2, r3))
  .catch((err) => console.error(err)); // Fails fast on first rejection

// Promise.allSettled - wait for all
Promise.allSettled([p1, p2]).then((results) => {
  results.forEach((r) => {
    if (r.status === "fulfilled") console.log(r.value);
    else console.error(r.reason);
  });
});

// Promise.race - first to settle
Promise.race([fast, slow]).then(console.log);

// Promise.any - first to fulfill
Promise.any([p1, p2]).then(console.log);
```

## Converting Callbacks to Promises

```javascript
function readFile(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, (err, data) => {
      if (err) reject(err);
      else resolve(data);
    });
  });
}
```

---
**←** [Previous: Callbacks](01-callbacks.md) | [Index](../README.md) | [Next: Async/Await →](03-async-await.md)
