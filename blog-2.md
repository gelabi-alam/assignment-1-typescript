How Generics Help Build Reusable and Strictly Typed Code:


Generics are an important feature of TypeScript. They help us write reusable code without losing type safety. Sometimes we need to write the same kind of function or structure for different data types. Without generics, we may repeat the same code again and again.

Generics solve this problem by allowing us to use a type like a variable. This makes our code flexible, reusable, and still strongly typed.

The problem without generics:

Suppose we want to create a function that returns the same value it receives.

```ts
function returnString(value: string): string {
  return value;
}

function returnNumber(value: number): number {
  return value;
}
```

This works, but the logic is repeated. The first function works for string, and the second function works for number. If we need the same logic for boolean or object, we have to write more functions.

We could use `any`, but that would remove type safety.

```ts
function returnValue(value: any): any {
  return value;
}
```

This function is reusable, but it is not safe. TypeScript cannot properly track the input and output type.

Using generics:

Generics allow us to write one function that works with different types and still keeps the correct type.

```ts
function returnValue<T>(value: T): T {
  return value;
}

const userName = returnValue<string>("Alice");
const userAge = returnValue<number>(20);
const isActive = returnValue<boolean>(true);
```

Here, `T` is a type variable. It works like a placeholder for the actual type.

When we pass a string, `T` becomes `string`. When we pass a number, `T` becomes `number`. When we pass a boolean, `T` becomes `boolean`.

So the same function works with different types, but TypeScript still knows the exact return type.

Generics with arrays:

Generics are also useful when working with arrays.

```ts
function getFirstElement<T>(items: T[]): T {
  return items[0];
}

const firstNumber = getFirstElement<number>([10, 20, 30]);
const firstName = getFirstElement<string>(["Alice", "Bob", "John"]);
```

In the first call, the function returns a number. In the second call, the function returns a string.

TypeScript can also infer the type automatically.

```ts
const firstNumber = getFirstElement([10, 20, 30]);
const firstName = getFirstElement(["Alice", "Bob", "John"]);
```

Here, TypeScript understands the type from the given array, so we do not always need to write the type manually.

Generics with interfaces:

Generics can also be used with interfaces. This is useful when the structure is the same, but the data type is different.

```ts
interface ApiResponse<T> {
  success: boolean;
  data: T;
}

const userResponse: ApiResponse<{ id: number; name: string }> = {
  success: true,
  data: {
    id: 1,
    name: "John Doe",
  },
};

const courseResponse: ApiResponse<{ title: string; price: number }> = {
  success: true,
  data: {
    title: "TypeScript Basics",
    price: 1500,
  },
};
```

Here, `ApiResponse` is reusable. The `success` property stays the same, but the `data` property can be different based on the situation.

For user data, `data` contains `id` and `name`. For course data, `data` contains `title` and `price`.

Generics with constraints:

Sometimes we want to make sure the generic type has a specific property. For this, we can use constraints.

```ts
function getName<T extends { name: string }>(item: T): string {
  return item.name;
}

const student = {
  name: "Alice",
  age: 20,
};

getName(student);
```

Here, `T extends { name: string }` means the argument must have a `name` property. The function is still flexible, but now it is also safe.

If an object does not have a `name` property, TypeScript will show an error.

Real example: getProperty

A common use of generics is getting a property from an object safely.

```ts
function getProperty<T, K extends keyof T>(object: T, key: K): T[K] {
  return object[key];
}

const user = {
  id: 1,
  name: "John Doe",
  age: 21,
};

getProperty(user, "name");
```

Here, `K extends keyof T` means the key must exist inside the object. So `"name"` is allowed because it exists in the `user` object.

But if we try to use a wrong key, TypeScript will show an error.

```ts
// getProperty(user, "email");
```

This helps us avoid mistakes while working with objects.

Why generics are useful:

Generics help us avoid code duplication. We do not need to write separate functions for string, number, boolean, object, or array when the logic is the same.

At the same time, generics help us avoid using `any`. So our code stays reusable and type-safe.

Generics are useful in real projects for API responses, reusable functions, form data, arrays, objects, and components.


Generics allow us to write reusable code while keeping strong type safety. They make functions and interfaces flexible without losing TypeScript's type checking.

Instead of using `any` or repeating the same code many times, generics help us write clean, reusable, and reliable TypeScript code.