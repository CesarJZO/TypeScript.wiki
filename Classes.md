# Classes

TypeScript is an object-oriented programming language. It supports classes, interfaces, inheritance, and polymorphism. But is not limited to it. It also supports functional programming, generics, and modules.

To declare a class in TypeScript, you use the `class` keyword. The syntax is as follows:

```typescript
class ClassName {
    // ...
}
```

It can have properties and methods. For example:

```typescript
class Person {
    firstName: string;
    lastName: string;

    constructor(firstName: string, lastName: string) {
        this.firstName = firstName;
        this.lastName = lastName;
    }

    getFullName(): string {
        return `${this.firstName} ${this.lastName}`;
    }
}
```

## Inheritance

To make a class inherit from another class, you use the `extends` keyword. For example:

```typescript
class Student extends Person {
    studentId: number;

    constructor(firstName: string, lastName: string, studentId: number) {
        super(firstName, lastName);
        this.studentId = studentId;
    }
}
```

## Polymorphism

To make a method override another method, you use the `override` keyword. For example:

```typescript
class Student extends Person {
    studentId: number;

    constructor(firstName: string, lastName: string, studentId: number) {
        super(firstName, lastName);
        this.studentId = studentId;
    }

    override getFullName(): string {
        return `${this.firstName} ${this.lastName} (${this.studentId})`;
    }
}
```

## Abstract classes

To make a class abstract, you use the `abstract` keyword. For example:

```typescript
abstract class Person {
    firstName: string;
    lastName: string;

    constructor(firstName: string, lastName: string) {
        this.firstName = firstName;
        this.lastName = lastName;
    }

    abstract getFullName(): string;
}
```

## Interfaces

To declare an interface in TypeScript, you use the `interface` keyword. The syntax is as follows:

```typescript
interface InterfaceName {
    // ...
}
```

An interface can have properties and methods, but they cannot have implementations. For example:

```typescript
interface Person {
    firstName: string;
    lastName: string;

    getFullName(): string;
}
```

To make a class implement an interface, you use the `implements` keyword. For example:

```typescript
class Student implements Person {
    firstName: string;
    lastName: string;
    studentId: number;

    constructor(firstName: string, lastName: string, studentId: number) {
        this.firstName = firstName;
        this.lastName = lastName;
        this.studentId = studentId;
    }

    getFullName(): string {
        return `${this.firstName} ${this.lastName} (${this.studentId})`;
    }
}
```

## Generics

To declare a generic class in TypeScript, you use the `class` keyword followed by the name of the class and the name of the generic type. For example:

```typescript
class ClassName<T> {
    // ...
}
```

To declare a generic method in TypeScript, you use the `function` keyword followed by the name of the method and the name of the generic type. For example:

```typescript
function methodName<T>(parameter: T): T {
    // ...
}
```

To declare a generic interface in TypeScript, you use the `interface` keyword followed by the name of the interface and the name of the generic type. For example:

```typescript
interface InterfaceName<T> {
    // ...
}
```
