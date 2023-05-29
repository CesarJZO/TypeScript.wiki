# Functions

In TypeScript, functions can be declared in two ways:

## Function declaration

Function declarations follow this syntax:

```typescript
function functionName(parameter1: type, parameter2: type): returnType {
    // function body
    return value;
}
```

## Function expression

Function expressions follow this syntax:

```typescript
let functionName = function(parameter1: type, parameter2: type): returnType {
    // function body
    return value;
}
```

## Optional parameters

Optional parameters are parameters that may or may not be passed to a function. To make a parameter optional, you add a question mark (`?`) after the parameter name. For example:

```typescript
function sayHello(name: string, greeting?: string): string {
    if (greeting) {
        return `${greeting} ${name}!`;
    } else {
        return `Hello ${name}!`;
    }
}
```
