# Conditionals in JavaScript

Conditionals control the flow of execution based on conditions.

## if Statement

```javascript
let age = 18;

if (age >= 18) {
  console.log("Adult");
}

if (age < 18) {
  console.log("Minor");
} else {
  console.log("Adult");
}
```

## if-else if-else

```javascript
let score = 85;

if (score >= 90) {
  console.log("A");
} else if (score >= 80) {
  console.log("B");
} else if (score >= 70) {
  console.log("C");
} else {
  console.log("F");
}
```

## switch Statement

```javascript
let day = 3;

switch (day) {
  case 1:
    console.log("Monday");
    break;
  case 2:
    console.log("Tuesday");
    break;
  case 3:
    console.log("Wednesday");
    break;
  default:
    console.log("Unknown");
}

// Fall-through (no break)
switch (x) {
  case 1:
  case 2:
    console.log("1 or 2");
    break;
}

// Switch with expressions
switch (true) {
  case score >= 90:
    grade = "A";
    break;
  case score >= 80:
    grade = "B";
    break;
}
```

## Ternary Operator

```javascript
let age = 20;
let status = age >= 18 ? "adult" : "minor";

// Nested ternary (avoid for readability)
let result = x > 0 ? "positive" : x < 0 ? "negative" : "zero";
```

## Truthy/Falsy in Conditionals

```javascript
let name = "";
if (name) {
  console.log("Has name");
} else {
  console.log("No name"); // This runs - "" is falsy
}

let count = 0;
if (count) {
  console.log("Has count");
} else {
  console.log("Zero"); // This runs - 0 is falsy
}

// Explicit check for null/undefined
if (value != null) {
  console.log("Has value");
}
```

---
**←** [Previous: Logical Assignment](../01-fundamentals/06-logical-assignment.md) | [Index](../README.md) | [Next: Loops →](02-loops.md)
