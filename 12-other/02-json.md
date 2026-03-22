# JSON in JavaScript

JavaScript Object Notation - lightweight data interchange format.

## JSON.stringify

Convert JavaScript value to JSON string.

```javascript
const obj = { name: "John", age: 30, active: true };
JSON.stringify(obj);
// '{"name":"John","age":30,"active":true}'

// With replacer (filter keys)
JSON.stringify(obj, ["name", "age"]);
// '{"name":"John","age":30}'

// With replacer function
JSON.stringify(obj, (key, value) => {
  if (key === "active") return undefined;
  return value;
});

// With spacing (pretty print)
JSON.stringify(obj, null, 2);
/*
{
  "name": "John",
  "age": 30,
  "active": true
}
*/

// Ignores functions, undefined, symbols
JSON.stringify({ a: 1, b: undefined, c: function() {} });
// '{"a":1}'
```

## JSON.parse

Parse JSON string to JavaScript value.

```javascript
const str = '{"name":"John","age":30}';
const obj = JSON.parse(str);
console.log(obj.name);  // "John"

// With reviver
JSON.parse('{"date":"2024-01-15"}', (key, value) => {
  if (key === "date") return new Date(value);
  return value;
});
```

## Common Patterns

```javascript
// Deep clone object (if no functions, undefined, etc.)
const clone = JSON.parse(JSON.stringify(original));

// Safe parse
function safeParse(str, fallback = null) {
  try {
    return JSON.parse(str);
  } catch {
    return fallback;
  }
}
```

---
**←** [Previous: Regular Expressions](01-regular-expressions.md) | [Index](../README.md) | [Next: Dates →](03-dates.md)
