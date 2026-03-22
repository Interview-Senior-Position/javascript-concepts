# Classes in JavaScript (ES6)

Classes are syntactic sugar over JavaScript's prototype-based inheritance.

## Class Declaration

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, I'm ${this.name}`;
  }
}

const person = new Person("John", 30);
console.log(person.greet());
```

## Getters & Setters

```javascript
class Rectangle {
  constructor(width, height) {
    this._width = width;
    this._height = height;
  }

  get area() {
    return this._width * this._height;
  }

  set width(value) {
    if (value > 0) this._width = value;
  }
}

const rect = new Rectangle(5, 10);
console.log(rect.area); // 50
```

## Static Methods & Properties

```javascript
class MathUtils {
  static PI = 3.14159;

  static add(a, b) {
    return a + b;
  }
}

console.log(MathUtils.PI);
console.log(MathUtils.add(2, 3));
```

## Inheritance (extends)

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    console.log(`${this.name} makes a sound`);
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);  // Must call before using this
    this.breed = breed;
  }
  speak() {
    console.log(`${this.name} barks`);
  }
}

const dog = new Dog("Max", "Labrador");
dog.speak(); // "Max barks"
```

## Private Fields (#)

```javascript
class Counter {
  #count = 0;  // Private

  increment() {
    this.#count++;
  }
  getCount() {
    return this.#count;
  }
}

const c = new Counter();
c.increment();
console.log(c.getCount()); // 1
// c.#count; // SyntaxError
```

---
**←** [Previous: Modules](03-modules.md) | [Index](../README.md) | [Next: Symbol & BigInt →](05-symbol-bigint.md)
