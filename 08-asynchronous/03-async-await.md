# Async/Await in JavaScript

Async/await provides a cleaner syntax for working with Promises.

## Basic Syntax

```javascript
async function fetchUser() {
  const response = await fetch("/api/user");
  const data = await response.json();
  return data;
}

// Async functions always return a Promise
fetchUser().then((user) => console.log(user));
```

## Error Handling

```javascript
async function fetchWithErrorHandling() {
  try {
    const res = await fetch("/api/data");
    if (!res.ok) throw new Error("Fetch failed");
    const data = await res.json();
    return data;
  } catch (err) {
    console.error(err);
    throw err; // Re-throw if needed
  } finally {
    console.log("Cleanup");
  }
}
```

## Sequential vs Parallel

```javascript
// Sequential (one after another)
async function sequential() {
  const a = await fetchA();
  const b = await fetchB();
  const c = await fetchC();
  return [a, b, c];
}

// Parallel (concurrent)
async function parallel() {
  const [a, b, c] = await Promise.all([
    fetchA(),
    fetchB(),
    fetchC()
  ]);
  return [a, b, c];
}
```

## Top-Level Await (ES2022)

```javascript
// In modules only
const data = await fetch("/api/config");
console.log(data);
```

## Await with Non-Promises

```javascript
// await wraps non-Promise in Promise.resolve
async function demo() {
  const value = await 42; // Same as await Promise.resolve(42)
  return value;
}
```

---
**←** [Previous: Promises](02-promises.md) | [Index](../README.md) | [Next: Event Loop →](04-event-loop.md)
