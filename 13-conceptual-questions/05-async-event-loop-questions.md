# Async and Event Loop Questions

1. **What is asynchronous programming?**  
   Non-blocking execution where tasks complete later.

2. **What is callback hell?**  
   Deeply nested callbacks that hurt readability and maintenance.

3. **What is a Promise?**  
   An object representing future completion or failure of an async task.

4. **Difference between `Promise.all` and `Promise.allSettled`?**  
   `all` fails fast; `allSettled` waits for all outcomes.

5. **Why use `async/await`?**  
   Cleaner, synchronous-looking syntax over Promises.

6. **What is the event loop?**  
   Mechanism that moves queued tasks to stack when stack is empty.

7. **Difference between microtask and macrotask queues?**  
   Microtasks (Promises) run before macrotasks (`setTimeout`, I/O).

---
**←** [Previous: Arrays and Objects](04-arrays-objects-questions.md) | [Conceptual Index](README.md) | [Next: Advanced, DOM, and Scenarios →](06-advanced-dom-scenarios-questions.md)
