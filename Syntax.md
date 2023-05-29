# Syntax

## Variables

To declare a variable in TypeScript, you use the `let` keyword. The syntax is as follows:

```typescript
let variableName: type = value;
```

The `type` is optional. TypeScript will infer the type of the variable based on the value assigned to it. For example:

```typescript
let firstName: "César";
```

## Constants

To declare a constant in TypeScript, you use the `const` keyword. The syntax is as follows:

```typescript
const constantName: type = value;
```

## Documentation comments

This type of comment is used to document code. It is used to generate documentation. For example:

```typescript
/**
 * This function returns the sum of two numbers
 * @param a The first number
 * @param b The second number
 * @returns The sum of a and b
 */
function sum(a: number, b: number): number {
    return a + b;
}
```

## Arrow syntax

Arrow syntax is used to define functions. It is similar to the lambda syntax in C#. For example:

```typescript
let sum = (a: number, b: number): number => {
    return a + b;
}
```

Also, if the function body is a single expression, you can omit the curly braces and the `return` keyword. For example:

```typescript
let sum = (a: number, b: number): number => a + b;
```
