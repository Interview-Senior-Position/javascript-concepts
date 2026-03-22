# Inheritance in JavaScript

## Prototype-Based Inheritance

```javascript
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function() {
  console.log(`${this.name} makes a sound`);
};

function Dog(name, breed) {
  Animal.call(this, name);  // Call parent constructor
  this.breed = breed;
}
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;
Dog.prototype.speak = function() {
  console.log(`${this.name} barks`);
};

const dog = new Dog("Max", "Labrador");
dog.speak(); // "Max barks"
```

## Class-Based Inheritance (ES6)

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
    super(name);  // Must call before this
    this.breed = breed;
  }
  speak() {
    super.speak();  // Call parent method
    console.log("Specifically: barks");
  }
}

const dog = new Dog("Max", "Labrador");
```

## super Keyword

```javascript
class Parent {
  greet() {
    return "Hello from Parent";
  }
}

class Child extends Parent {
  greet() {
    return super.greet() + " - overridden by Child";
  }
}
```

## Object.create for Composition

```javascript
const canEat = {
  eat() {
    console.log("Eating");
  }
};
const canWalk = {
  walk() {
    console.log("Walking");
  }
};

const person = Object.assign({}, canEat, canWalk);
person.eat();
person.walk();
```

---
**←** [Previous: Prototypes](03-prototypes.md) | [Index](../README.md) | [Next: Closures →](../11-advanced/01-closures.md)
