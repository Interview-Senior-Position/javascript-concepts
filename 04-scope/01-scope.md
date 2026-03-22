# Scope & Scope Chain in JavaScript

Scope determines the visibility and accessibility of variables.

## Global Scope

```javascript
var globalVar = "I'm global";
let globalLet = "I'm global";
const globalConst = "I'm global";

function test() {
  console.log(globalVar);   // Accessible
  console.log(globalLet);  // Accessible
  console.log(globalConst);// Accessible
}

// Variables without var/let/const become global (in non-strict mode)
function badPractice() {
  undeclared = "Oops! Global";
}
```

## Function Scope

```javascript
function myFunc() {
  var functionScoped = "I exist only in myFunc";
  let alsoFunctionScoped = "Same here";
  
  if (true) {
    var stillHere = "var is function-scoped";
    let blockOnly = "let is block-scoped";
  }
  console.log(stillHere);  // "var is function-scoped"
  // console.log(blockOnly); // ReferenceError
}
// console.log(functionScoped); // ReferenceError
```

## Block Scope (let, const)

```javascript
if (true) {
  let blockVar = "only in block";
  const blockConst = "only in block";
  var functionVar = "leaks to function/global";
}
// console.log(blockVar);   // ReferenceError
// console.log(blockConst); // ReferenceError
console.log(functionVar);  // "leaks to function/global"

for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 0, 1, 2
}
for (var j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 100); // 3, 3, 3
}
```

## Lexical Scope (Static Scope)

```javascript
function outer() {
  const x = 10;
  
  function inner() {
    console.log(x); // 10 - inner has access to outer's scope
  }
  inner();
}
outer();
```

## Scope Chain

```javascript
const global = "global";

function a() {
  const aVar = "a";
  
  function b() {
    const bVar = "b";
    console.log(bVar);  // "b" - own scope
    console.log(aVar);  // "a" - parent scope
    console.log(global);// "global" - global scope
  }
  b();
}
a();
```

---
**←** [Previous: Callbacks & Higher-Order](../03-functions/04-callbacks-higher-order.md) | [Index](../README.md) | [Next: Hoisting →](02-hoisting.md)
