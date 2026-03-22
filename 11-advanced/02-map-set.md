# Map & Set in JavaScript

## Map

Key-value collection. Keys can be any type (unlike plain objects).

```javascript
const map = new Map();

map.set("name", "John");
map.set(1, "one");
map.set({ id: 1 }, "object key");

map.get("name");     // "John"
map.has("name");     // true
map.delete("name");
map.size;            // Number of entries
map.clear();

// Iteration
map.forEach((value, key) => console.log(key, value));

for (const [key, value] of map) {
  console.log(key, value);
}

// From array of pairs
const m = new Map([["a", 1], ["b", 2]]);
```

## Set

Collection of unique values (no duplicates).

```javascript
const set = new Set([1, 2, 2, 3, 3, 3]);
console.log(set); // Set(3) { 1, 2, 3 }

set.add(4);
set.add(2);  // No duplicate
set.has(2);  // true
set.delete(2);
set.size;

// Iteration
for (const value of set) {
  console.log(value);
}

// Remove duplicates from array
const arr = [1, 2, 2, 3, 3];
const unique = [...new Set(arr)]; // [1, 2, 3]
```

## WeakMap & WeakSet

Hold weak references - entries can be garbage collected when no other reference exists.

```javascript
const weakMap = new WeakMap();
let obj = { data: "value" };
weakMap.set(obj, "metadata");
obj = null;  // Entry may be GC'd

// Keys must be objects
// No iteration, no size
```

---
**←** [Previous: Closures](01-closures.md) | [Index](../README.md) | [Next: Iterators & Generators →](03-iterators-generators.md)
