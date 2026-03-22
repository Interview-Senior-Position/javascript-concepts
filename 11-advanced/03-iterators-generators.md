# Iterators & Generators in JavaScript

## Iterators

Objects that define a sequence and a return value when done.

```javascript
const iterable = {
  [Symbol.iterator]() {
    let step = 0;
    return {
      next() {
        step++;
        if (step <= 3) {
          return { value: step, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};

for (const val of iterable) {
  console.log(val); // 1, 2, 3
}
```

## Generators

Functions that can be paused and resumed. Use `function*` and `yield`.

```javascript
function* idGenerator() {
  let id = 1;
  while (true) {
    yield id++;
  }
}

const gen = idGenerator();
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }
```

## Generator Examples

```javascript
// Simple range
function* range(start, end) {
  for (let i = start; i <= end; i++) {
    yield i;
  }
}
[...range(1, 5)]; // [1, 2, 3, 4, 5]

// Lazy evaluation
function* fetchPages() {
  yield fetch("/page1");
  yield fetch("/page2");
  yield fetch("/page3");
}
```

## yield*

```javascript
function* gen1() {
  yield 1;
  yield* [2, 3];  // Delegate to another iterable
  yield 4;
}
[...gen1()]; // [1, 2, 3, 4]
```

---
**←** [Previous: Map & Set](02-map-set.md) | [Index](../README.md) | [Next: Proxy & Reflect →](04-proxy-reflect.md)
