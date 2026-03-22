# Template Literals in JavaScript

Template literals use backticks (`) for strings with embedded expressions.

## Basic Syntax

```javascript
const name = "John";
const greeting = `Hello, ${name}!`;
console.log(greeting); // "Hello, John!"

// Expressions
const a = 5, b = 10;
console.log(`Sum: ${a + b}`); // "Sum: 15"

// Function calls
console.log(`UpperCase: ${name.toUpperCase()}`);
```

## Multi-Line Strings

```javascript
const multiline = `
  Line 1
  Line 2
  Line 3
`;

// Before template literals:
const oldWay = "Line 1\n" +
               "Line 2\n" +
               "Line 3";
```

## Tagged Templates

```javascript
function tag(strings, ...values) {
  console.log(strings);  // ["Hello ", "!"]
  console.log(values);   // ["John"]
  return strings[0] + values[0].toUpperCase() + strings[1];
}

const result = tag`Hello ${"john"}!`;
console.log(result); // "Hello JOHN!"

// Usage: escaping HTML, i18n
function html(strings, ...values) {
  return strings.reduce((acc, str, i) => {
    const val = (values[i] || "").toString()
      .replace(/&/g, "&amp;")
      .replace(/</g, "&lt;");
    return acc + str + val;
  }, "");
}
const userInput = "<script>alert('xss')</script>";
console.log(html`<div>${userInput}</div>`);
// "<div>&lt;script&gt;alert('xss')&lt;/script&gt;</div>"
```

---
**←** [Previous: Object Destructuring](../06-objects/03-object-destructuring.md) | [Index](../README.md) | [Next: Spread & Rest →](02-spread-rest.md)
