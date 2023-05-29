# Data Types

In TypeScript, there are several data types that we can use to declare a variable. These are:

- `number`
- `string`
- `boolean`
- `any` but we should avoid using this. Why would be we using TypeScript if we're going to use `any`?
- `void`

## Number

The `number` data type is used to represent both integers and floating point numbers. For example:

```typescript
let age: number = 22;
let pi: number = 3.14;
```

Numbers can also be represented in hexadecimal, octal, and binary. For example:

```typescript
let hex: number = 0xf00d;
let oct: number = 0o744;
let bin: number = 0b1010;
```

## String

The `string` data type is used to represent text. For example:

```typescript
let firstName: string = "César";
let lastName: string = "Zárate";
```

Strings can also be represented using template strings. For example:

```typescript
let fullName: string = `${firstName} ${lastName}`;
```

## Boolean

The `boolean` data type is used to represent a logical value. It can only have two values: `true` or `false`. For example:

```typescript
let isStudent: boolean = true;
```

## Any

The `any` data type is used to represent any type. For example:

```typescript
let foo: any = "bar";
```

In this example, the variable `foo` can be assigned any value. This is not recommended because it defeats the purpose of using TypeScript.

## Void

The `void` data type is used to represent the absence of a value. For example:

```typescript
function sayHello(name: string): void {
    console.log(`Hello ${name}!`);
}
```

It is used as the return type of functions that do not return a value. It can also be used as the type of a variable that does not have a value yet. For example:

```typescript
let foo: void;
```

In this example, the variable `foo` can only be assigned `undefined` or `null`.
