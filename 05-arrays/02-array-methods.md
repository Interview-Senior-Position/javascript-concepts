# Array Methods in JavaScript

## Immutable Methods (Return New Array)

```javascript
const arr = [1, 2, 3, 4, 5];

// map - transform each element
const doubled = arr.map(x => x * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter - keep elements that pass test
const evens = arr.filter(x => x % 2 === 0);
console.log(evens); // [2, 4]

// slice - extract portion (start, end)
const slice1 = arr.slice(1, 4);  // [2, 3, 4]
const copy = arr.slice();        // Shallow copy
const lastTwo = arr.slice(-2);  // [4, 5]

// concat - merge arrays
const merged = arr.concat([6, 7]);
console.log(merged); // [1, 2, 3, 4, 5, 6, 7]

// flat - flatten nested arrays
const nested = [1, [2, [3, 4]]];
console.log(nested.flat(2)); // [1, 2, 3, 4]
```

## reduce - Single Value

```javascript
const numbers = [1, 2, 3, 4, 5];

const sum = numbers.reduce((acc, n) => acc + n, 0);
console.log(sum); // 15

const product = numbers.reduce((acc, n) => acc * n, 1);
console.log(product); // 120

const max = numbers.reduce((a, b) => Math.max(a, b));
console.log(max); // 5

// Group by
const words = ["one", "two", "three"];
const byLength = words.reduce((acc, word) => {
  const len = word.length;
  (acc[len] = acc[len] || []).push(word);
  return acc;
}, {});
console.log(byLength); // { 3: ["one", "two"], 5: ["three"] }
```

## Mutating Methods

```javascript
let arr = [3, 1, 4, 1, 5];

// sort (modifies in place!)
arr.sort((a, b) => a - b);
console.log(arr); // [1, 1, 3, 4, 5]

// reverse
arr.reverse();
console.log(arr); // [5, 4, 3, 1, 1]

// splice - add/remove (index, deleteCount, ...items)
arr = [1, 2, 3, 4, 5];
arr.splice(2, 1);        // Remove 1 at index 2 → [1, 2, 4, 5]
arr.splice(2, 0, 3);     // Insert 3 at index 2 → [1, 2, 3, 4, 5]
arr.splice(2, 1, 99);    // Replace → [1, 2, 99, 4, 5]
```

## Search & Check

```javascript
const arr = [1, 2, 3, 4, 5];

arr.indexOf(3);       // 2
arr.indexOf(10);      // -1
arr.includes(3);      // true
arr.find(x => x > 3); // 4
arr.findIndex(x => x > 3); // 3

arr.some(x => x > 4);   // true
arr.every(x => x > 0);  // true
```

---
**←** [Previous: Array Basics](01-array-basics.md) | [Index](../README.md) | [Next: Array Destructuring →](03-array-destructuring.md)
