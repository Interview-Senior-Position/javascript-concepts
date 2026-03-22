# Loops in JavaScript

Loops execute a block of code repeatedly.

## for Loop

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i); // 0, 1, 2, 3, 4
}

// Loop through array
const arr = [10, 20, 30];
for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);
}

// for...of (values)
for (const value of arr) {
  console.log(value); // 10, 20, 30
}

// for...in (keys - use for objects)
const obj = { a: 1, b: 2 };
for (const key in obj) {
  console.log(key, obj[key]); // a 1, b 2
}
```

## while Loop

```javascript
let i = 0;
while (i < 5) {
  console.log(i);
  i++;
}

// Condition checked before execution
let j = 10;
while (j < 5) {
  console.log(j); // Never runs
}
```

## do-while Loop

```javascript
let k = 0;
do {
  console.log(k);
  k++;
} while (k < 5);

// Runs at least once
let m = 10;
do {
  console.log(m); // Runs once, logs 10
} while (m < 5);
```

## Array forEach

```javascript
const items = [1, 2, 3];
items.forEach((item, index) => {
  console.log(index, item);
});
// 0 1, 1 2, 2 3

// Note: forEach cannot be broken with break
```

## Nested Loops

```javascript
for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    console.log(i, j);
  }
}
// 0 0, 0 1, 0 2, 1 0, ...
```

---
**←** [Previous: Conditionals](01-conditionals.md) | [Index](../README.md) | [Next: Break & Continue →](03-break-continue.md)
