# Optional Chaining & Nullish Coalescing

## Optional Chaining (?.)

Safely access nested properties without checking each level.

```javascript
const user = {
  name: "John",
  address: {
    city: "NYC",
    zip: "10001"
  }
};

// Without optional chaining
const city1 = user && user.address && user.address.city;

// With optional chaining
const city2 = user?.address?.city;
console.log(city2); // "NYC"

// With missing property
const user2 = { name: "Jane" };
console.log(user2?.address?.city); // undefined (no error)

// Optional chaining with function calls
const fn = null;
fn?.(); // undefined (doesn't throw)

// With arrays
const arr = [1, 2, 3];
console.log(arr?.[0]); // 1
```

## Nullish Coalescing (??)

Returns right-hand side when left-hand is `null` or `undefined` only.

```javascript
// vs || (which treats 0, "", false as falsy)
const value1 = 0 ?? "default";   // 0
const value2 = 0 || "default";   // "default"

const value3 = "" ?? "default";   // ""
const value4 = "" || "default";   // "default"

const value5 = null ?? "default";     // "default"
const value6 = undefined ?? "default";// "default"
```

## Combined Usage

```javascript
const config = {
  timeout: 0,
  retries: null
};

const timeout = config?.timeout ?? 5000;  // 0 (0 is valid)
const retries = config?.retries ?? 3;     // 3 (null triggers default)

// Chaining
const city = user?.address?.city ?? "Unknown";
```

---
**←** [Previous: Symbol & BigInt](05-symbol-bigint.md) | [Index](../README.md) | [Next: Callbacks →](../08-asynchronous/01-callbacks.md)
