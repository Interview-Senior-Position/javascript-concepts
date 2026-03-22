# Object Basics in JavaScript

Objects store key-value pairs. Keys are strings (or Symbols); values can be anything.

## Creating Objects

```javascript
// Object literal
const user = {
  name: "John",
  age: 30,
  "full name": "John Doe"  // Quotes for special keys
};

// Using constructor
const obj = new Object();
obj.key = "value";

// Object.create
const proto = { greet: () => "Hi" };
const child = Object.create(proto);
```

## Accessing Properties

```javascript
const user = { name: "John", age: 30 };

// Dot notation
console.log(user.name);   // "John"

// Bracket notation (required for dynamic/special keys)
console.log(user["age"]); // 30
const key = "name";
console.log(user[key]);   // "John"
console.log(user["full name"]); // For keys with spaces
```

## Adding & Modifying

```javascript
const obj = { a: 1 };

obj.b = 2;           // Add
obj["c"] = 3;        // Add
obj.a = 10;          // Modify

// Computed property names (ES6)
const key = "dynamic";
const obj2 = {
  [key]: "value",
  ["key" + 1]: "value1",
  [Symbol("id")]: 123
};
```

## Property Shorthand

```javascript
const name = "John";
const age = 30;

const user = {
  name,    // Same as name: name
  age,
  greet() {  // Method shorthand
    return `Hi, ${this.name}`;
  }
};
```

## Deleting Properties

```javascript
const obj = { a: 1, b: 2 };
delete obj.b;
console.log(obj); // { a: 1 }
```

---
**←** [Previous: Array Destructuring](../05-arrays/03-array-destructuring.md) | [Index](../README.md) | [Next: Object Methods →](02-object-methods.md)
