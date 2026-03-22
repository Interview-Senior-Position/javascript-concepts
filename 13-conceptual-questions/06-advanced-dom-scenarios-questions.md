# Advanced, DOM, and Scenario Questions

1. **How is `this` determined in JavaScript?**  
   By call-site (except arrow functions, which inherit outer `this`).

2. **What do `call`, `apply`, and `bind` do?**  
   They explicitly set `this`; `bind` returns a new function.

3. **What is a closure?**  
   A function that retains access to outer scope variables.

4. **What is optional chaining (`?.`)?**  
   Safe property/method access on possibly nullish values.

5. **What is nullish coalescing (`??`)?**  
   Fallback only for `null` or `undefined`, not all falsy values.

6. **What is event delegation?**  
   Listening on a parent and handling child events via `event.target`.

7. **Why does a `var` loop with `setTimeout` print `3, 3, 3`?**  
   Because `var` is function-scoped; callbacks share one `i`.

8. **How do you fix the `var` loop issue?**  
   Use `let`, IIFE, or pass value into callback scope.

---
**←** [Previous: Async and Event Loop](05-async-event-loop-questions.md) | [Conceptual Index](README.md) | [All-in-One Q&A →](01-javascript-conceptual-questions.md)
