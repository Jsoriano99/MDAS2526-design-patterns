# Design Patterns Documentation

## Table of Contents
1. [Introduction](#introduction)
2. [Installation Instructions](#installation-instructions)
3. [Project Structure](#project-structure)
4. [Design Patterns](#design-patterns)
   - [Factory Pattern](#factory-pattern)
   - [Adapter Pattern](#adapter-pattern)
   - [Bridge Pattern](#bridge-pattern)
   - [Composite Pattern](#composite-pattern)
   - [Facade Pattern](#facade-pattern)

## Introduction
This documentation provides comprehensive information about various design patterns used in software development. Design patterns are essential for creating reusable and maintainable code.

## Installation Instructions
To set up the project, follow these steps:
1. Clone the repository:
   ```bash
   git clone https://github.com/Jsoriano99/MDAS2526-design-patterns.git
   ```
2. Navigate into the project directory:
   ```bash
   cd MDAS2526-design-patterns
   ```
3. Install the dependencies:
   ```bash
   npm install
   ```

## Project Structure
The project structure is organized as follows:
```
MDAS2526-design-patterns/
├── src/
│   ├── factory/
│   ├── adapter/
│   ├── bridge/
│   ├── composite/
│   └── facade/
├── README.md
└── package.json
```

## Design Patterns
### Factory Pattern
The Factory Pattern is a creational pattern that provides an interface for creating objects in a superclass but allows subclasses to alter the type of objects that will be created.

#### Example:
```javascript
class AnimalFactory {
    static createAnimal(type) {
        switch(type) {
            case 'dog': return new Dog();
            case 'cat': return new Cat();
            default: throw new Error('Unknown animal type');
        }
    }
}
```

### Adapter Pattern
The Adapter Pattern allows objects with incompatible interfaces to work together. It acts as a bridge between two incompatible interfaces.

#### Example:
```javascript
class OldSystem {
    request() {
        return 'Old system response';
    }
}

class NewSystem {
    specificRequest() {
        return 'New system response';
    }
}

class Adapter {
    constructor(newSystem) {
        this.newSystem = newSystem;
    }

    request() {
        return this.newSystem.specificRequest();
    }
}
```

### Bridge Pattern
The Bridge Pattern separates an object’s interface from its implementation. This enables the two to vary independently.

#### Example:
```javascript
class Shape {
    constructor(drawAPI) {
        this.drawAPI = drawAPI;
    }

    draw() {} // Abstract method
}

class Circle extends Shape {
    constructor(x, y, radius, drawAPI) {
        super(drawAPI);
        this.x = x;
        this.y = y;
        this.radius = radius;
    }

    draw() {
        this.drawAPI.drawCircle(this.x, this.y, this.radius);
    }
}
```

### Composite Pattern
The Composite Pattern is used to treat individual objects and compositions of objects uniformly. It allows clients to work with tree structures of objects.

#### Example:
```javascript
class Component {
    operation() {}
}

class Leaf extends Component {
    operation() {
        return 'Leaf';
    }
}

class Composite extends Component {
    constructor() {
        this.children = [];
    }

    add(child) {
        this.children.push(child);
    }

    operation() {
        return this.children.map(child => child.operation()).join('+');
    }
}
```

### Facade Pattern
The Facade Pattern provides a simplified interface to a complex subsystem. It defines a higher-level interface that makes the subsystem easier to use.

#### Example:
```javascript
class SubsystemA {
    operationA() {
        return 'Subsystem A, Method A';
    }
}

class SubsystemB {
    operationB() {
        return 'Subsystem B, Method B';
    }
}

class Facade {
    constructor() {
        this.subsystemA = new SubsystemA();
        this.subsystemB = new SubsystemB();
    }

    operation() {
        return `${this.subsystemA.operationA()} + ${this.subsystemB.operationB()}`;
    }
}
```

---
This document aims to serve as a foundational guide for understanding the specified design patterns. Happy coding!