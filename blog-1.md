Why `any` is a Type Safety Hole and `unknown` is a Safer Choice:


TypeScript helps developers write safer JavaScript by checking types before running the code. But sometimes we need to work with data whose type is not clear. This can happen when data comes from an API, user input, or any external source.

In these situations, developers may use `any` or `unknown`. Both can accept any type of value, but they are not equally safe. The `any` type can break TypeScript's type safety, while `unknown` forces us to check the type before using the value.

Why `any` is called a type safety hole:

The `any` type tells TypeScript to stop checking the value. When a variable is typed as `any`, TypeScript allows almost any operation on it. This can create runtime errors because TypeScript cannot protect us anymore.

```ts
let data: any = "Hello TypeScript";

data.toUpperCase();
data.toFixed(2);
```

In this example, `data.toUpperCase()` works because `data` is a string. But `data.toFixed(2)` is wrong because `toFixed()` is a number method, not a string method.

Still, TypeScript will not show an error because `data` is typed as `any`. That is why `any` is called a type safety hole. It creates a hole in TypeScript's checking system.

Why `unknown` is safer

The `unknown` type also allows us to store any kind of value. But it does not allow us to use the value directly. We must check the type first.

```ts
let value: unknown = "Hello TypeScript";

if (typeof value === "string") {
  value.toUpperCase();
}
```

Here, TypeScript allows `toUpperCase()` only after checking that `value` is a string.

If we try to use an `unknown` value without checking, TypeScript will show an error.

```ts
let value: unknown = 100;

// This is not allowed without checking the type
// value.toFixed(2);
```

To use it safely, we need to check the type first.

```ts
let value: unknown = 100;

if (typeof value === "number") {
  value.toFixed(2);
}
```

What is type narrowing?

Type narrowing means checking a broad type and making it more specific. When we use `typeof`, TypeScript understands the actual type inside that condition.

```ts
function checkValue(value: unknown): string {
  if (typeof value === "string") {
    return "String value";
  }

  if (typeof value === "number") {
    return "Number value";
  }

  return "Other value";
}
```

At first, `value` is `unknown`. But inside this block:

```ts
if (typeof value === "string") {
  return "String value";
}
```

TypeScript understands that `value` is a string.

Again, inside this block:

```ts
if (typeof value === "number") {
  return "Number value";
}
```

TypeScript understands that `value` is a number.

This process is called type narrowing.

`any` vs `unknown`

```ts
let firstValue: any = "TypeScript";
let secondValue: unknown = "TypeScript";

firstValue.toFixed(2);

if (typeof secondValue === "string") {
  secondValue.toUpperCase();
}
```

Here, `firstValue.toFixed(2)` is risky because TypeScript does not check it properly. But `secondValue.toUpperCase()` is safe because we checked that `secondValue` is a string first.

So, `unknown` is better than `any` when we do not know the type of data.


The `any` type removes TypeScript's type checking and can cause runtime errors. It should be avoided when possible.

The `unknown` type is safer because it accepts unpredictable data but forces us to check the type before using it. Type narrowing helps us confirm the exact type of a value before performing operations on it. This makes our TypeScript code safer, cleaner, and more reliable.