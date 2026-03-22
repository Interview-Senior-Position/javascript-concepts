# Type Conversion & Coercion in JavaScript

JavaScript automatically converts types in certain contexts (coercion) or you can explicitly convert (conversion).

## Explicit Conversion

### To String

```javascript
String(123);       // "123"
String(true);      // "true"
String(null);      // "null"
String(undefined); // "undefined"
(123).toString();  // "123"
true.toString();   // "true"
// null.toString();  // TypeError
```

### To Number

```javascript
Number("123");     // 123
Number("123abc");  // NaN
Number("");        // 0
Number(true);      // 1
Number(false);     // 0
Number(null);      // 0
Number(undefined); // NaN

parseInt("123px");   // 123
parseInt("101", 2);  // 5 (binary)
parseFloat("3.14");  // 3.14
```

### To Boolean

```javascript
Boolean(1);        // true
Boolean(0);        // false
Boolean("");       // false
Boolean("hello");  // true
Boolean(null);     // false
Boolean(undefined);// false
Boolean(NaN);      // false
Boolean([]);       // true (empty array is truthy!)
Boolean({});       // true
```

## Implicit Coercion

### String Concatenation

```javascript
"5" + 3;      // "53" - number coerced to string
5 + "3";      // "53"
"5" + true;   // "5true"
"5" + null;   // "5null"
```

### Numeric Context

```javascript
"5" - 3;      // 2 - string coerced to number
"5" * "2";    // 10
"10" / "2";   // 5
+"42";        // 42 (unary plus)
```

### Loose Equality (==)

```javascript
5 == "5";     // true
null == undefined;  // true
0 == false;   // true
"" == false;  // true
```

## Falsy Values

```javascript
// These values are falsy (coerce to false)
false
0, -0, 0n
""
null
undefined
NaN

// Everything else is truthy
if ([]) console.log("truthy");  // truthy
if ({}) console.log("truthy");  // truthy
```

## Common Pitfalls

```javascript
// Array + Number
[] + 1;        // "1" ([] becomes "")
[1, 2] + [3]; // "1,23" (arrays toString then concatenate)

// Object conversion
{} + [];       // 0 (confusing due to block vs object)
[] + {};       // "[object Object]"

// Best practice: use strict equality
5 === 5;       // true
5 === "5";    // false
```

---
**←** [Previous: Operators](03-operators.md) | [Index](../README.md) | [Next: Comments →](05-comments.md)
