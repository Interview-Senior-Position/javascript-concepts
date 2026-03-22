# Object Destructuring in JavaScript

Destructuring extracts properties from objects into variables.

## Basic Destructuring

```javascript
const user = { name: "John", age: 30, city: "NYC" };

const { name, age } = user;
console.log(name, age); // "John" 30

// Different variable names
const { name: userName, age: userAge } = user;
console.log(userName, userAge); // "John" 30

// Default values
const { name: n, country = "USA" } = user;
console.log(n, country); // "John" "USA"
```

## Nested Destructuring

```javascript
const user = {
  name: "John",
  address: {
    city: "NYC",
    zip: "10001"
  }
};

const { address: { city, zip } } = user;
console.log(city, zip); // "NYC" "10001"

const { address: { city: userCity } } = user;
console.log(userCity); // "NYC"
```

## Rest in Destructuring

```javascript
const obj = { a: 1, b: 2, c: 3 };
const { a, ...rest } = obj;
console.log(a, rest); // 1 { b: 2, c: 3 }
```

## Function Parameters

```javascript
function greet({ name, age }) {
  return `Hello ${name}, you are ${age}`;
}
greet({ name: "John", age: 30 });

function withDefaults({ name = "Guest", age = 0 } = {}) {
  return { name, age };
}
withDefaults(); // { name: "Guest", age: 0 }
```

## Dynamic Keys

```javascript
const obj = { a: 1, b: 2 };
const key = "a";
const { [key]: value } = obj;
console.log(value); // 1
```

---
**←** [Previous: Object Methods](02-object-methods.md) | [Index](../README.md) | [Next: Template Literals →](../07-es6-features/01-template-literals.md)
