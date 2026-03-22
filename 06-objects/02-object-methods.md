# Object Methods in JavaScript

## Static Object Methods

```javascript
const obj = { a: 1, b: 2, c: 3 };

// Get keys, values, entries
Object.keys(obj);    // ["a", "b", "c"]
Object.values(obj);  // [1, 2, 3]
Object.entries(obj); // [["a", 1], ["b", 2], ["c", 3]]

// Check property
Object.hasOwn(obj, "a");  // true (ES2022)
obj.hasOwnProperty("a");  // true (legacy)

// Copy
const copy = Object.assign({}, obj);
const spread = { ...obj };

// Merge
Object.assign({ a: 1 }, { b: 2 }, { c: 3 });
// { a: 1, b: 2, c: 3 }

// Freeze - prevent changes
const frozen = Object.freeze({ x: 1 });
// frozen.x = 2;  // Fails in strict mode

// Seal - prevent add/delete, allow modify
const sealed = Object.seal({ x: 1 });
sealed.x = 2;  // OK
// sealed.y = 3;  // Fails
```

## Object Iteration

```javascript
const user = { name: "John", age: 30 };

for (const key of Object.keys(user)) {
  console.log(key, user[key]);
}

for (const [key, value] of Object.entries(user)) {
  console.log(key, value);
}

Object.entries(user).forEach(([key, value]) => {
  console.log(`${key}: ${value}`);
});
```

## Object.fromEntries

```javascript
const entries = [["a", 1], ["b", 2], ["c", 3]];
const obj = Object.fromEntries(entries);
console.log(obj); // { a: 1, b: 2, c: 3 }

// Map to Object
const map = new Map([["x", 10], ["y", 20]]);
const fromMap = Object.fromEntries(map);
```

---
**←** [Previous: Object Basics](01-object-basics.md) | [Index](../README.md) | [Next: Object Destructuring →](03-object-destructuring.md)
