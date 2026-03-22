# Prototypes in JavaScript

JavaScript uses prototypes for inheritance. Every object has a hidden `[[Prototype]]`.

## Prototype Chain

```javascript
const obj = {};
console.log(obj.__proto__);           // Object.prototype
console.log(Object.getPrototypeOf(obj)); // Same (preferred)
```

## Setting Prototype

```javascript
const parent = { name: "Parent" };
const child = Object.create(parent);
child.age = 10;

console.log(child.name); // "Parent" - from prototype
console.log(child.hasOwnProperty("name")); // false
```

## Constructor Prototype

```javascript
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function() {
  return `Hi, ${this.name}`;
};

const p = new Person("John");
console.log(p.greet()); // "Hi, John"
console.log(Object.getPrototypeOf(p) === Person.prototype); // true
```

## Prototype vs Instance

```javascript
function Animal() {}
Animal.prototype.legs = 4;

const dog = new Animal();
dog.legs = 2; // Shadows prototype
console.log(dog.legs);        // 2 (own property)
console.log(dog.__proto__.legs); // 4
delete dog.legs;
console.log(dog.legs);        // 4 (from prototype)
```

## hasOwnProperty

```javascript
const obj = { a: 1 };
obj.__proto__.b = 2;

obj.hasOwnProperty("a"); // true
obj.hasOwnProperty("b"); // false - from prototype
```

---
**←** [Previous: bind, call, apply](02-bind-call-apply.md) | [Index](../README.md) | [Next: Inheritance →](04-inheritance.md)
