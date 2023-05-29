# Operators

## Arithmetic Operators

The following arithmetic operators are available:

- `+` Additive
- `-` Subtraction
- `*` Multiplication
- `/` Division
- `%` Modulus
- `++` Increment
- `--` Decrement
- `**` Exponentiation
- `+=` Add and assign
- `-=` Subtract and assign
- `*=` Multiply and assign
- `/=` Divide and assign
- `%=` Modulus and assign
- `**=` Exponentiation and assign
- `++` Increment
- `--` Decrement

## Comparison Operators

The following comparison operators are available:

- `==` Equal. This operator checks if the operands are equal. But it does not check if the operands are of the same type.
- `===` Strict equal. This operator checks if the operands are equal and of the same type.
- `!=` Not equal. This operator checks if the operands are not equal. But it does not check if the operands are of the same type.
- `!==` Strict not equal. This operator checks if the operands are not equal or not of the same type.
- `>` Greater than
- `<` Less than
- `>=` Greater than or equal
- `<=` Less than or equal
- `?:` Ternary. This operator is used to write `if` statements. For example:

```typescript
condition ? trueValue : falseValue;
```

- `??` Nullish coalescing. This operator returns the right-hand side operand if the left-hand side operand is `null` or `undefined`. Otherwise, it returns the left-hand side operand. For example:

```typescript
let foo = null ?? "bar"; // foo is "bar"
let baz = "baz" ?? "qux"; // baz is "baz"
```

## Logical Operators

The following logical operators are available:

- `&&` Logical AND
- `||` Logical OR
- `!` Logical NOT
