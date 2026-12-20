---
title: 'TypeScript Conditional Types: Write Types That Adapt to Their Input'
date: '2026-12-16'
image: cover.jpg
excerpt: Conditional types let TypeScript pick one type or another based on a condition — here is how they work and where they are genuinely useful.
isFeatured: false
belt: brown
---

Conditional types are one of the more powerful corners of TypeScript's type system. The basic form looks almost identical to a JavaScript ternary:

```ts
type IsString<T> = T extends string ? 'yes' : 'no';

type A = IsString<string>;  // 'yes'
type B = IsString<number>;  // 'no'
```

The question is not "is this value a string at runtime?" — it is "does the type `T` satisfy the constraint `string`?" The check happens entirely at compile time.

## Distributive Conditional Types

The surprising behaviour of conditional types is *distribution* over unions. When `T` is a naked type parameter (not wrapped in `[]` or another type), TypeScript applies the conditional to each member of a union separately and returns a union of the results:

```ts
type IsArray<T> = T extends any[] ? true : false;

type R1 = IsArray<string | number[]>;
// => (string extends any[] ? true : false) | (number[] extends any[] ? true : false)
// => false | true
// => boolean
```

This is usually what you want. If you need to compare a union as a whole rather than distribute across it, wrap `T` in a tuple:

```ts
// Distributes: checks each member
type Naked<T>   = T extends string ? 'yes' : 'no';
type N = Naked<'a' | 1>;  // 'yes' | 'no'

// Does not distribute: compares the full union
type Wrapped<T> = [T] extends [string] ? 'yes' : 'no';
type W = Wrapped<'a' | 1>;  // 'no'
```

## Extracting Types with `infer`

The `infer` keyword lets you *capture* a part of a type while you are checking it. It can only appear inside the `extends` clause of a conditional type, and the captured variable is available in the true branch.

```ts
type ReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type R1 = ReturnType<() => string>;          // string
type R2 = ReturnType<() => Promise<number>>; // Promise<number>
```

This is exactly how the built-in `ReturnType<T>` utility works. The same pattern extracts other shapes:

```ts
// First element of a tuple
type Head<T extends unknown[]> = T extends [infer H, ...unknown[]] ? H : never;
type H = Head<[string, number, boolean]>;  // string

// Element type of an array
type Item<T> = T extends (infer E)[] ? E : never;
type I = Item<Date[]>;  // Date

// Unwrap a Promise one level
type Unwrap<T> = T extends Promise<infer V> ? V : T;
type P = Unwrap<Promise<string>>;  // string
// TypeScript 4.5+ ships the recursive version as the built-in Awaited<T>
```

## Built-In Utilities Built on Conditional Types

Several utility types in TypeScript's standard library are implemented with conditional types. Seeing them written out shows that there is no magic — they are ordinary TypeScript:

```ts
// Remove null and undefined
type NonNullable<T> = T extends null | undefined ? never : T;

// Extract the parameter tuple of a function
type Parameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;

// Extract first parameter only
type FirstParam<T extends (...args: any) => any> =
  T extends (first: infer F, ...rest: any[]) => any ? F : never;

type FP = FirstParam<(id: number, name: string) => void>; // number
```

## Filtering Unions with `never`

`never` is the empty type — a union that contains `never` just drops it. Distributing a conditional that returns `never` for unwanted members is a standard way to filter a union:

```ts
type OnlyStrings<T> = T extends string ? T : never;

type Mixed   = 'a' | 1 | 'b' | false;
type Strings = OnlyStrings<Mixed>;  // 'a' | 'b'
```

This is exactly what the built-in `Extract<T, U>` and `Exclude<T, U>` utilities do:

```ts
type Extract<T, U> = T extends U ? T : never;
type Exclude<T, U> = T extends U ? never : T;

type Letters = Extract<'a' | 1 | 'b' | 2, string>;  // 'a' | 'b'
type Numbers = Exclude<'a' | 1 | 'b' | 2, string>;  // 1 | 2
```

## A Realistic Example: Keys Whose Values Are Functions

Here is a utility that maps an object type to only the keys whose values are callable:

```ts
type FunctionKeys<T> = {
  [K in keyof T]: T[K] extends (...args: any[]) => any ? K : never;
}[keyof T];

interface Controller {
  name: string;
  id: number;
  save(): Promise<void>;
  destroy(): void;
}

type Methods = FunctionKeys<Controller>;  // 'save' | 'destroy'
```

The mapped type assigns the key name when the value is a function, or `never` otherwise. Indexing the result with `[keyof T]` collapses it to a union and drops all the `never` values automatically.

## Deep Conditional Chains: Proceed with Caution

Conditional types can be nested, and sometimes that is the right tool:

```ts
type Flatten<T> =
  T extends Array<infer E> ? Flatten<E> :
  T extends Promise<infer V> ? Flatten<V> :
  T;

type F1 = Flatten<number[][][]>;         // number
type F2 = Flatten<Promise<string[]>>;    // string
```

Recursive conditional types like this work in TypeScript 4.1+ but can get slow at scale. If your conditional chain runs more than two or three levels deep, check whether a mapped type or a simpler overload set achieves the same goal with less compile-time overhead.

## When to Reach for Conditional Types

**Good fits:**
- Building utility types that depend on the *shape* of a generic argument.
- Extracting types from functions, arrays, promises, or tuples using `infer`.
- Filtering a union to only the members you want.

**Step back when:**
- A plain `Extract`, `Exclude`, or `NonNullable` already does the job.
- Function overloads more clearly express a function that behaves differently for different inputs.
- The resulting type is so complex that callers need to look up docs to understand what they will get.

## Quick Reference

| Pattern | What it does |
|---|---|
| `T extends U ? X : Y` | Type-level conditional |
| Naked `T` over a union | Distributes: each member evaluated separately |
| `[T] extends [U]` | Prevents distribution; compares the whole union |
| `infer R` in `extends` | Captures a type from a matched structure |
| `never` in the false branch | Filters a union by dropping unwanted members |

The built-in utilities — `ReturnType`, `Parameters`, `Awaited`, `Extract`, `Exclude`, `NonNullable` — cover the common cases. Conditional types are most valuable when you need to go beyond those, building generic wrappers or type-level transformations that keep downstream code precise without manual annotation.


## Further Reading

- [TypeScript Utility Types](/posts/typescript-utility-types) — the built-in helpers, many of which are conditional types under the hood
- [TypeScript Generics](/posts/typescript-generics) — the foundation conditional types build on
- [Template Literal Types](/posts/typescript-template-literal-types) — combine with `infer` to parse string types
