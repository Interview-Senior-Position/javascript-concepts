# Fundamentals Questions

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

8. **What is the temporal dead zone (TDZ)?**  
   The time from entering scope until `let`/`const` declaration is executed.

---
**←** [Conceptual Index](README.md) | [Next: Scope and Functions →](03-scope-functions-questions.md)
