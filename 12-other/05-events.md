# Events in JavaScript

Handling user interactions and browser events.

## Adding Event Listeners

```javascript
const button = document.querySelector("#btn");

// addEventListener (preferred)
button.addEventListener("click", (event) => {
  console.log("Clicked", event.target);
});

// Multiple handlers for same event
button.addEventListener("click", handler1);
button.addEventListener("click", handler2);

// Remove listener (must use same function reference)
button.removeEventListener("click", handler1);
```

## Event Object

```javascript
element.addEventListener("click", (e) => {
  e.target;        // Element that triggered
  e.currentTarget; // Element with listener
  e.type;          // "click"
  e.preventDefault();  // Prevent default (e.g. link navigation)
  e.stopPropagation(); // Stop bubbling
});
```

## Event Phases

1. Capturing (document → target)
2. Target
3. Bubbling (target → document)

```javascript
// Use capture phase
element.addEventListener("click", handler, true);

// Once - auto remove after first trigger
element.addEventListener("click", handler, { once: true });
```

## Event Delegation

```javascript
// Attach to parent, use target
document.querySelector("#list").addEventListener("click", (e) => {
  if (e.target.matches("li")) {
    console.log("Clicked:", e.target.textContent);
  }
});
```

## Common Events

```javascript
// Mouse
"click", "dblclick", "mousedown", "mouseup", "mouseover", "mouseout"

// Keyboard
"keydown", "keyup", "keypress"

// Form
"submit", "input", "change", "focus", "blur"

// Window
"load", "resize", "scroll"
```

---
**←** [Previous: DOM Basics](04-dom-basics.md) | [Index](../README.md) | [Next: Variables →](../01-fundamentals/01-variables.md)
