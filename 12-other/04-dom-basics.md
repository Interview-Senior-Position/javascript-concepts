# DOM Basics in JavaScript

The Document Object Model represents HTML as a tree of nodes.

## Selecting Elements

```javascript
// Single element
document.getElementById("myId");
document.querySelector(".myClass");
document.querySelector("[data-id='123']");

// Multiple elements
document.getElementsByClassName("myClass");
document.getElementsByTagName("div");
document.querySelectorAll(".myClass");
```

## Modifying Content

```javascript
const el = document.querySelector("#app");

el.textContent = "New text";       // Plain text, no HTML
el.innerText = "New text";        // Visible text
el.innerHTML = "<strong>Bold</strong>";  // HTML (careful with XSS)
```

## Creating & Modifying Elements

```javascript
const div = document.createElement("div");
div.id = "newDiv";
div.className = "container";

const text = document.createTextNode("Hello");
div.appendChild(text);

document.body.appendChild(div);

// Remove
div.remove();
// Or: div.parentNode.removeChild(div);
```

## Attributes & Properties

```javascript
el.getAttribute("data-id");
el.setAttribute("data-id", "123");
el.removeAttribute("data-id");
el.hasAttribute("data-id");

// Properties (reflect to attributes for standard ones)
el.id = "newId";
el.className = "active";
el.classList.add("new");
el.classList.remove("old");
el.classList.toggle("active");
```

## Traversing

```javascript
el.parentElement;
el.children;
el.firstElementChild;
el.lastElementChild;
el.nextElementSibling;
el.previousElementSibling;
```

---
**←** [Previous: Dates](03-dates.md) | [Index](../README.md) | [Next: Events →](05-events.md)
