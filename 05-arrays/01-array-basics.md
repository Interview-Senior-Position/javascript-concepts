# Array Basics in JavaScript

Arrays are ordered, indexed collections that can hold any type of value.

## Creating Arrays

```javascript
// Array literal
const arr1 = [1, 2, 3];
const arr2 = ["a", "b", "c"];
const mixed = [1, "two", true, { name: "John" }, [4, 5]];

// Array constructor
const arr3 = new Array(1, 2, 3);
const empty = new Array(5);  // Creates [empty × 5]

// Array.of
const arr4 = Array.of(1, 2, 3);
const single = Array.of(7);  // [7], not [empty × 7]

// Array.from
const fromStr = Array.from("hello");  // ["h","e","l","l","o"]
const fromSet = Array.from(new Set([1, 2, 2, 3])); // [1, 2, 3]
```

## Accessing Elements

```javascript
const arr = [10, 20, 30, 40];
console.log(arr[0]);   // 10
console.log(arr[2]);   // 30
console.log(arr[10]);  // undefined

// Length
console.log(arr.length); // 4
arr[4] = 50;
console.log(arr.length); // 5

// Last element
console.log(arr[arr.length - 1]); // 50
```

## Modifying Arrays

```javascript
const arr = [1, 2, 3];

// Add to end
arr.push(4);        // [1, 2, 3, 4]
arr.push(5, 6);     // [1, 2, 3, 4, 5, 6]

// Remove from end
arr.pop();          // returns 6, arr = [1, 2, 3, 4, 5]

// Add to start
arr.unshift(0);     // [0, 1, 2, 3, 4, 5]

// Remove from start
arr.shift();        // returns 0, arr = [1, 2, 3, 4, 5]

// Modify by index
arr[0] = 100;       // [100, 2, 3, 4, 5]
```

## Sparse Arrays

```javascript
const sparse = [1, , 3];  // Hole at index 1
console.log(sparse.length); // 3
console.log(sparse[1]);    // undefined
console.log(1 in sparse);  // false
```

---
**←** [Previous: Hoisting](../04-scope/02-hoisting.md) | [Index](../README.md) | [Next: Array Methods →](02-array-methods.md)
