# Statements

## If

The `if` statement is used to execute a block of code if a condition is true. For example:

```typescript
if (condition) {
    // code to execute if condition is true
} else {
    // code to execute if condition is false
}
```

Ternary operators can also be used to write `if` statements. For example:

```typescript
condition ? trueValue : falseValue;
```

## Switch

The `switch` statement is used to execute a block of code depending on the value of a variable. For example:

```typescript
switch (variable) {
    case value1:
        // code to execute if variable is equal to value1
        break;
    case value2:
        // code to execute if variable is equal to value2
        break;
    default:
        // code to execute if variable is not equal to any of the values
}
```

Also, there is the `switch` expression. It is used to assign a value to a variable depending on the value of another variable. For example:

```typescript
let foo = switch (variable) {
    case value1:
        value1;
        break;
    case value2:
        value2;
        break;
    default:
        defaultValue;
}
```

## For

The `for` statement is used to execute a block of code a certain number of times. For example:

```typescript
for (let i = 0; i < 10; i++) {
    // code to execute
}
```

## While

The `while` statement is a loop that is used to execute a block of code while a condition is true. For example:

```typescript
while (condition) {
    // code to execute
}
```
