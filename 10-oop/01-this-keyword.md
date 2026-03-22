# this Keyword in JavaScript

`this` refers to the execution context. Its value depends on how a function is called.

## Global Context

```javascript
console.log(this); // In browser: Window, In Node: global object
```

## Object Method

```javascript
const obj = {
  name: "John",
  greet() {
    console.log(this.name); // "John" - this = obj
  }
};
obj.greet();
```

## Losing this

```javascript
const obj = {
  name: "John",
  greet() {
    console.log(this.name);
  }
};

const fn = obj.greet;
fn(); // undefined - this is lost (strict: undefined, non-strict: global)
```

## Function Call (not method)

```javascript
function showThis() {
  console.log(this);
}
showThis(); // In strict mode: undefined. Otherwise: global
```

## Arrow Functions (no own this)

```javascript
const obj = {
  name: "John",
  regular: function() {
    console.log(this.name); // "John"
  },
  arrow: () => {
    console.log(this.name); // undefined - inherits from outer scope
  }
};
```

## Constructor (new)

```javascript
function Person(name) {
  this.name = name; // this = new object
}
const p = new Person("John");
console.log(p.name); // "John"
```

---
**←** [Previous: Error Types](../09-error-handling/02-error-types.md) | [Index](../README.md) | [Next: bind, call, apply →](02-bind-call-apply.md)
