# Proxy & Reflect in JavaScript

## Proxy

Creates a proxy for an object to intercept and customize operations.

```javascript
const target = { name: "John", age: 30 };

const handler = {
  get(obj, prop) {
    console.log(`Getting ${prop}`);
    return obj[prop];
  },
  set(obj, prop, value) {
    console.log(`Setting ${prop} to ${value}`);
    obj[prop] = value;
    return true;
  }
};

const proxy = new Proxy(target, handler);
console.log(proxy.name);  // "Getting name" \n "John"
proxy.age = 31;           // "Setting age to 31"
```

## Common Proxy Traps

```javascript
const handler = {
  get(obj, prop) { /* ... */ },
  set(obj, prop, value) { /* ... */ },
  has(obj, prop) { /* 'prop' in obj */ },
  deleteProperty(obj, prop) { /* delete obj[prop] */ },
  apply(target, thisArg, args) { /* for function proxies */ },
  construct(target, args) { /* new target(...args) */ }
};
```

## Reflect

Provides methods that mirror Proxy traps. Used inside handlers.

```javascript
const handler = {
  get(target, prop) {
    console.log(`Getting ${prop}`);
    return Reflect.get(target, prop);
  },
  set(target, prop, value) {
    return Reflect.set(target, prop, value);
  }
};
```

## Use Cases

```javascript
// Validation
const validator = {
  set(obj, prop, value) {
    if (prop === "age" && (typeof value !== "number" || value < 0)) {
      throw new Error("Invalid age");
    }
    obj[prop] = value;
    return true;
  }
};
```

---
**←** [Previous: Iterators & Generators](03-iterators-generators.md) | [Index](../README.md) | [Next: Strict Mode →](05-strict-mode.md)
