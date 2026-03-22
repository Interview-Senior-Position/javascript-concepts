# Comments & Best Practices in JavaScript

## Single-Line Comments

```javascript
// This is a single-line comment
let x = 10; // Inline comment
```

## Multi-Line Comments

```javascript
/*
  This is a multi-line comment.
  Use it for longer explanations
  or temporarily disabling code.
*/

/*
console.log("disabled");
let unused = 1;
*/
```

## JSDoc Comments (Documentation)

```javascript
/**
 * Adds two numbers together
 * @param {number} a - First number
 * @param {number} b - Second number
 * @returns {number} Sum of a and b
 */
function add(a, b) {
  return a + b;
}

/**
 * Creates a user object
 * @param {string} name - User's name
 * @param {number} age - User's age
 * @returns {{name: string, age: number}}
 */
function createUser(name, age) {
  return { name, age };
}
```

## Best Practices

```javascript
// 1. Use meaningful variable names
let userCount = 0;      // Good
let uc = 0;             // Avoid (unless in small scope)

// 2. Prefer const for values that don't change
const MAX_RETRIES = 3;
const API_URL = "https://api.example.com";

// 3. Use camelCase for variables and functions
let userName = "John";
function getUserName() {}

// 4. Use UPPER_SNAKE_CASE for constants
const PI = 3.14159;

// 5. Avoid magic numbers
const MIN_AGE = 18;
if (age >= MIN_AGE) { }
```

---
**←** [Previous: Type Conversion](04-type-conversion.md) | [Index](../README.md) | [Next: Logical Assignment →](06-logical-assignment.md)
