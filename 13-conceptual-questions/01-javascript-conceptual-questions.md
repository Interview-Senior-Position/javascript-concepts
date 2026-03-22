# JavaScript Conceptual Questions (with Short Answers)

Use this file for interview prep, revision, and self-testing.

## Fundamentals

1. **What is the difference between `var`, `let`, and `const`?**  
   `var` is function-scoped and can be re-declared; `let`/`const` are block-scoped, and only `let` can be reassigned.

2. **What are primitive data types in JavaScript?**  
   `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`.

3. **Why does `typeof null` return `"object"`?**  
   It is a historical bug kept for backward compatibility.

4. **What is `NaN`?**  
   A special number value representing an invalid numeric result.

5. **Difference between `==` and `===`?**  
   `==` does type coercion; `===` compares value and type strictly.

6. **What are falsy values in JavaScript?**  
   `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

7. **What is type coercion?**  
   Automatic conversion of one type to another by JavaScript.

8. **What is a template literal?**  
   A backtick string that supports interpolation with `${...}` and multiline text.

9. **What is the temporal dead zone (TDZ)?**  
   The time from entering scope until `let`/`const` declaration is executed.

10. **Why should we prefer `const` by default?**  
    It prevents accidental reassignment and makes intent clearer.

## Scope and Hoisting

11. **What is scope in JavaScript?**  
    The current context where variables are accessible.

12. **What is lexical scope?**  
    Scope is determined by where code is written, not where it is called.

13. **What is the scope chain?**  
    JavaScript searches current scope, then parent scopes, up to global scope.

14. **What is hoisting?**  
    Declarations are processed before execution of code.

15. **Are `let` and `const` hoisted?**  
    Yes, but uninitialized until declaration line (TDZ).

16. **How are function declarations and function expressions hoisted differently?**  
    Function declarations are fully hoisted; function expressions are not.

## Functions

17. **What is a first-class function?**  
    A function that can be stored, passed, and returned like any value.

18. **What is a higher-order function?**  
    A function that takes or returns another function.

19. **What is a callback function?**  
    A function passed into another function to be executed later.

20. **Difference between parameters and arguments?**  
    Parameters are in function definition; arguments are actual call values.

21. **What are default parameters?**  
    Fallback values used when an argument is missing/`undefined`.

22. **What is a rest parameter?**  
    `...args` collects remaining arguments into an array.

23. **How do arrow functions differ from regular functions?**  
    Arrow functions have lexical `this`, no `arguments`, and cannot be constructors.

24. **When should arrow functions be avoided?**  
    For object methods that depend on dynamic `this`.

## Arrays and Objects

25. **Difference between `map`, `filter`, and `reduce`?**  
    `map` transforms, `filter` selects, `reduce` accumulates into one value.

26. **What is array destructuring?**  
    Extracting array values into variables by pattern.

27. **What is object destructuring?**  
    Extracting object properties into variables by key names.

28. **What does spread (`...`) do?**  
    Expands iterable/object values into individual elements/properties.

29. **What does rest (`...`) do?**  
    Collects multiple values into one array/object.

30. **Difference between shallow and deep copy?**  
    Shallow copies nested references; deep copies nested structures too.

31. **When to use `Object.keys`, `Object.values`, `Object.entries`?**  
    To iterate object keys, values, or key-value pairs.

32. **How is `Object.freeze` different from `Object.seal`?**  
    `freeze`: no add/delete/update; `seal`: no add/delete, but update allowed.

## Asynchronous JavaScript

33. **What is asynchronous programming?**  
    Non-blocking execution where tasks complete later.

34. **What problem do callbacks solve?**  
    They allow code to run after async tasks finish.

35. **What is callback hell?**  
    Deeply nested callbacks that hurt readability and maintenance.

36. **What is a Promise?**  
    An object representing future completion or failure of an async task.

37. **Promise states?**  
    `pending`, `fulfilled`, `rejected`.

38. **Difference between `Promise.all` and `Promise.allSettled`?**  
    `all` fails fast; `allSettled` waits for all outcomes.

39. **Why use `async/await`?**  
    Cleaner, synchronous-looking syntax over Promises.

40. **Can `await` be used outside async functions?**  
    Only in modules with top-level await support.

41. **How do you handle async errors?**  
    Use `try/catch` with `await` or `.catch()` on Promises.

## Event Loop and Runtime

42. **What is the call stack?**  
    Structure where function calls are pushed and popped.

43. **What is the event loop?**  
    Mechanism that moves queued tasks to stack when stack is empty.

44. **Difference between microtask and macrotask queues?**  
    Microtasks (Promises) run before macrotasks (`setTimeout`, I/O).

45. **Why does `setTimeout(fn, 0)` not run immediately?**  
    It waits until current stack and microtasks are finished.

## Error Handling

46. **What does `try...catch...finally` do?**  
    Captures errors; `finally` always runs for cleanup.

47. **When should you throw custom errors?**  
    When domain-specific error context improves handling/debugging.

48. **Difference between syntax and runtime errors?**  
    Syntax errors happen before execution; runtime errors happen during execution.

49. **Why avoid swallowing errors silently?**  
    It hides failures and makes debugging difficult.

## `this`, OOP, and Prototypes

50. **How is `this` determined?**  
    By call-site (except arrow functions, which inherit outer `this`).

51. **What do `call`, `apply`, and `bind` do?**  
    They explicitly set `this`; `bind` returns a new function.

52. **What is a prototype?**  
    An object used for property/method inheritance.

53. **What is prototype chaining?**  
    Lookup path through linked prototypes when property not found.

54. **Are classes in JavaScript truly class-based?**  
    Syntax is class-like, but inheritance is still prototype-based.

55. **What does `super` do in classes?**  
    Accesses parent constructor/methods in subclasses.

## ES6+ and Advanced

56. **What problem do modules solve?**  
    Encapsulation, reusability, and dependency organization.

57. **Difference between named and default export?**  
    Named exports are multiple per module; default is one primary export.

58. **What is optional chaining (`?.`)?**  
    Safe property/method access on possibly nullish values.

59. **What is nullish coalescing (`??`)?**  
    Fallback only for `null` or `undefined`, not all falsy values.

60. **When to use `Map` over object?**  
    When keys are dynamic/non-string or order/size APIs matter.

61. **When to use `Set`?**  
    For unique collections and quick membership checks.

62. **What is a closure?**  
    A function that retains access to outer scope variables.

63. **Real use cases of closures?**  
    Data privacy, currying, memoization, factories.

64. **What is an IIFE and why use it?**  
    Immediately executed function used for isolated scope.

65. **What are generators?**  
    Functions that pause/resume with `yield`, producing lazy sequences.

66. **What is `Symbol` mainly used for?**  
    Creating unique property keys.

67. **When do you need `BigInt`?**  
    For integers beyond `Number.MAX_SAFE_INTEGER`.

68. **What are Proxy and Reflect used for?**  
    Intercepting object operations and forwarding default behavior.

69. **What is strict mode?**  
    A safer subset of JS that forbids error-prone patterns.

## Browser and DOM

70. **Difference between `innerHTML`, `textContent`, and `innerText`?**  
    `innerHTML` parses HTML, `textContent` sets raw text, `innerText` respects rendered visibility.

71. **What is event bubbling?**  
    Event propagation from target element up to ancestors.

72. **What is event capturing?**  
    Event propagation from root down to target before bubbling.

73. **What is event delegation?**  
    Listening on a parent and handling child events via `event.target`.

74. **Why call `preventDefault()`?**  
    To stop default browser action for an event.

75. **Why call `stopPropagation()`?**  
    To stop event flow to parent listeners.

## Scenario-Based Questions

76. **Why does this print `3, 3, 3` in a loop with `var` + `setTimeout`?**  
    Because `var` is function-scoped; all callbacks share one `i`.

77. **How would you fix the previous issue?**  
    Use `let`, IIFE, or pass value into callback scope.

78. **Why can `0 || "default"` be risky for config values?**  
    `||` treats `0` as falsy; use `??` for nullish-only fallback.

79. **Why does mutating a copied object sometimes affect original?**  
    Because spread/Object.assign is shallow for nested objects.

80. **How do you optimize many DOM event listeners in a list?**  
    Use event delegation at parent level.

---
**←** [Index](../README.md)
