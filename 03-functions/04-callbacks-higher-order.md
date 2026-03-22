# Callbacks & Higher-Order Functions

## Callback Functions

A callback is a function passed as an argument to another function.

```javascript
function greet(name, callback) {
  console.log(`Hello, ${name}`);
  callback();
}

greet("John", function() {
  console.log("Callback executed!");
});

// With arrow function
greet("Jane", () => console.log("Done!"));
```

## Higher-Order Functions

Functions that take other functions as arguments or return functions.

```javascript
// Function as argument
function operate(a, b, operation) {
  return operation(a, b);
}
console.log(operate(5, 3, (x, y) => x + y));  // 8
console.log(operate(5, 3, (x, y) => x * y));  // 15

// Function as return value
function multiplier(factor) {
  return function(number) {
    return number * factor;
  };
}
const double = multiplier(2);
const triple = multiplier(3);
console.log(double(5));  // 10
console.log(triple(5));  // 15
```

## Built-in Higher-Order Functions

```javascript
// Array.map
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);
console.log(doubled); // [2, 4, 6]

// Array.filter
const evens = numbers.filter(n => n % 2 === 0);
console.log(evens); // [2]

// Array.reduce
const sum = numbers.reduce((acc, n) => acc + n, 0);
console.log(sum); // 6

// Array.forEach
numbers.forEach((n, i) => console.log(`Index ${i}: ${n}`));
```

## Callback Hell & Solutions

```javascript
// Callback hell (nested callbacks)
getData(function(a) {
  getMoreData(a, function(b) {
    getEvenMoreData(b, function(c) {
      console.log(c);
    });
  });
});

// Solution: Promises or async/await
async function fetchData() {
  const a = await getData();
  const b = await getMoreData(a);
  const c = await getEvenMoreData(b);
  return c;
}
```

---
**←** [Previous: Parameters & Arguments](03-parameters-arguments.md) | [Index](../README.md) | [Next: Scope →](../04-scope/01-scope.md)
