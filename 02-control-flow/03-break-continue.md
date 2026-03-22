# Break & Continue in JavaScript

`break` and `continue` alter the flow of loops.

## break

Exits the loop immediately.

```javascript
for (let i = 0; i < 10; i++) {
  if (i === 5) {
    break;
  }
  console.log(i); // 0, 1, 2, 3, 4
}

// break in switch
switch (x) {
  case 1:
    doSomething();
    break; // Exit switch
  default:
    break;
}

// Labeled break (outer loop)
outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (i === 1 && j === 1) {
      break outer; // Break out of both loops
    }
    console.log(i, j);
  }
}
```

## continue

Skips the current iteration and continues to the next.

```javascript
for (let i = 0; i < 6; i++) {
  if (i % 2 === 0) {
    continue; // Skip even numbers
  }
  console.log(i); // 1, 3, 5
}

// Filter-like pattern with continue
const numbers = [1, 2, 3, 4, 5];
for (const n of numbers) {
  if (n < 3) continue;
  console.log(n); // 3, 4, 5
}

// Labeled continue
outer: for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) continue outer; // Skip to next i
    console.log(i, j);
  }
}
```

## break vs return

```javascript
function findFirstEven(arr) {
  for (const n of arr) {
    if (n % 2 === 0) {
      return n; // Exits function, returns value
    }
  }
  return null;
}

function processUntilLimit(arr, limit) {
  for (const item of arr) {
    if (item > limit) break; // Exits loop only
    console.log(item);
  }
}
```

---
**←** [Previous: Loops](02-loops.md) | [Index](../README.md) | [Next: Function Basics →](../03-functions/01-function-basics.md)
