# Data Types in JavaScript

JavaScript is dynamically typed. There are 8 data types: 7 primitives and 1 object type.

## Primitive Types

### 1. undefined

```javascript
let x;
console.log(x);        // undefined
console.log(typeof x); // "undefined"

let obj = {};
console.log(obj.foo);  // undefined
```

### 2. null

```javascript
let empty = null;
console.log(typeof empty); // "object" (historic bug)
```

### 3. Boolean

```javascript
let isTrue = true;
let isFalse = false;
console.log(Boolean(0));   // false
console.log(Boolean(""));  // false
console.log(Boolean(null)); // false
console.log(Boolean(1));   // true
```

### 4. Number

```javascript
let integer = 42;
let decimal = 3.14;
let negative = -10;
let infinity = Infinity;
let notANumber = NaN;

console.log(typeof 42);     // "number"
console.log(0.1 + 0.2);    // 0.30000000000000004
console.log(Number("123")); // 123
```

### 5. BigInt

```javascript
let big = 9007199254740991n;
let huge = BigInt("9007199254740991");
// Cannot mix BigInt with Number in arithmetic
// console.log(big + 1); // TypeError
console.log(big + 1n);    // 9007199254740992n
```

### 6. String

```javascript
let single = 'Hello';
let double = "World";
let template = `Hello ${single}`;

console.log("Hello".length);   // 5
console.log("Hello"[0]);      // "H"
```

### 7. Symbol

```javascript
let sym1 = Symbol("id");
let sym2 = Symbol("id");
console.log(sym1 === sym2); // false - symbols are unique

let obj = {
  [sym1]: "value"
};
console.log(obj[sym1]); // "value"
```

## Object Type (Reference Type)

```javascript
let user = { name: "John", age: 30 };
let arr = [1, 2, 3];
let fn = function() {};
let date = new Date();

console.log(typeof user); // "object"
console.log(typeof arr);  // "object"
console.log(typeof fn);   // "function"
```

## typeof Operator

```javascript
console.log(typeof 42);           // "number"
console.log(typeof "hello");      // "string"
console.log(typeof true);         // "boolean"
console.log(typeof undefined);    // "undefined"
console.log(typeof null);         // "object"
console.log(typeof {});           // "object"
console.log(typeof []);           // "object"
console.log(typeof function(){}); // "function"
```

---
**←** [Previous: Variables](01-variables.md) | [Index](../README.md) | [Next: Operators →](03-operators.md)
