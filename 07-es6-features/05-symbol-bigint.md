# Symbol & BigInt in JavaScript

## Symbol

Unique and immutable primitive, often used for object property keys.

```javascript
// Create symbols
const sym1 = Symbol();
const sym2 = Symbol("description");

console.log(sym1 === sym2); // false - always unique

// Use as object key
const obj = {
  [Symbol("id")]: 123,
  name: "John"
};
console.log(Object.keys(obj)); // ["name"] - symbols not in keys
console.log(Object.getOwnPropertySymbols(obj)); // [Symbol(id)]

// Well-known symbols
const arr = [1, 2, 3];
arr[Symbol.iterator]; // Used by for...of

// Symbol.for - global registry
const globalSym = Symbol.for("shared");
console.log(Symbol.for("shared") === globalSym); // true
console.log(Symbol.keyFor(globalSym)); // "shared"
```

## BigInt

Arbitrary-precision integers for numbers beyond Number.MAX_SAFE_INTEGER.

```javascript
// Create BigInt
const big1 = 123456789012345678901234567890n;
const big2 = BigInt("123456789012345678901234567890");

console.log(Number.MAX_SAFE_INTEGER); // 9007199254740991

// Operations (cannot mix with Number)
const a = 10n;
const b = 20n;
console.log(a + b);   // 30n
console.log(a * 2n);  // 20n
// console.log(a + 1);  // TypeError

// Convert
Number(10n);  // 10
BigInt(10);   // 10n
```

## Use Cases

```javascript
// Symbol: unique keys, prevent property collision
const CACHE = Symbol("cache");
object[CACHE] = new Map();

// BigInt: precise financial calculations, large IDs
const amount = 9999999999999999n;
```

---
**←** [Previous: Classes](04-classes.md) | [Index](../README.md) | [Next: Optional Chaining & Nullish →](06-optional-chaining-nullish.md)
