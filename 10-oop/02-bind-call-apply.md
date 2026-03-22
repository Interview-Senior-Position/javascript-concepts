# bind, call, apply in JavaScript

Methods to explicitly set `this` and pass arguments.

## call

Invokes function with given `this` and arguments (comma-separated).

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const user = { name: "John" };
greet.call(user, "Hello", "!"); // "Hello, John!"
```

## apply

Same as call but arguments as array.

```javascript
greet.apply(user, ["Hi", "?"]); // "Hi, John?"

// Useful with variadic functions
const numbers = [5, 6, 2, 3, 7];
Math.max.apply(null, numbers); // 7
Math.max(...numbers); // Same with spread
```

## bind

Returns new function with `this` and optionally args pre-bound.

```javascript
const boundGreet = greet.bind(user, "Hello");
boundGreet("!"); // "Hello, John!"

// Fix this for callbacks
const obj = {
  name: "John",
  onClick() {
    console.log(this.name);
  }
};
button.addEventListener("click", obj.onClick.bind(obj));
```

## Comparison

```javascript
// call:   fn.call(thisArg, arg1, arg2)
// apply:  fn.apply(thisArg, [arg1, arg2])
// bind:   fn.bind(thisArg, arg1)(arg2)  - returns function
```

---
**←** [Previous: this Keyword](01-this-keyword.md) | [Index](../README.md) | [Next: Prototypes →](03-prototypes.md)
