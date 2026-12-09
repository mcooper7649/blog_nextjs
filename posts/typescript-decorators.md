---
title: 'TypeScript Decorators: Annotate Classes and Methods Without Repeating Yourself'
date: '2026-12-09'
image: cover.jpg
excerpt: Standard TypeScript 5 decorators let you annotate classes, methods, and fields with reusable behaviour — logging, validation, and memoization without polluting your business logic.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A craftsman workbench scattered with ornate rubber stamps and inkpads, a brass hanko seal pressed into soft wax beside calligraphy paper, the central stamped impression painted vermilion'
---

## What decorators actually are

Decorators are functions that run at class-definition time. They receive the thing being decorated — a class, a method, a field — and can wrap, replace, or augment it. The result lands back in your code as if you wrote it that way.

TypeScript 5.0 added support for the TC39 standard decorator proposal. These are distinct from the older `experimentalDecorators` system: no special `tsconfig.json` flags required, different context API, and proper type inference baked in.

## Setup

Standard decorators work out of the box in TypeScript 5.0+. The only requirement is a modern `target`:

```json
{
  "compilerOptions": {
    "target": "ES2022"
  }
}
```

If you have `"experimentalDecorators": true` already in your config, the two systems conflict. Keep the flag for now and migrate incrementally, or remove it once you have converted all your decorators.

## Method decorators

A method decorator receives the original method and a context object; whatever it returns replaces the method.

```typescript
function log<This, Args extends unknown[], Return>(
  target: (this: This, ...args: Args) => Return,
  context: ClassMethodDecoratorContext
) {
  return function (this: This, ...args: Args): Return {
    console.log(`→ ${String(context.name)}`, args);
    const result = target.apply(this, args);
    console.log(`← ${String(context.name)}`, result);
    return result;
  };
}

class OrderService {
  @log
  placeOrder(item: string, qty: number) {
    return { item, qty, id: crypto.randomUUID() };
  }
}

const svc = new OrderService();
svc.placeOrder('keyboard', 1);
// → placeOrder [ 'keyboard', 1 ]
// ← placeOrder { item: 'keyboard', qty: 1, id: '...' }
```

The generic parameters keep the return type correct so callers still see a fully-typed result — no `unknown` leaking out.

## Class decorators

A class decorator can register the class, patch its prototype, or return a subclass. Here is a simple service registry:

```typescript
const registry = new Map<string, Function>();

function register(target: Function, context: ClassDecoratorContext) {
  registry.set(String(context.name), target);
}

@register
class UserRepository {
  findById(id: string) { /* … */ }
}

@register
class OrderRepository {
  findByUser(userId: string) { /* … */ }
}

console.log([...registry.keys()]); // ['UserRepository', 'OrderRepository']
```

This pattern is common in dependency-injection containers and plugin systems where classes need to announce themselves at startup.

## Auto-accessor decorators

Plain field decorators only transform the *initial* value. To intercept every read and write you need the `accessor` keyword, which creates a private backing field with a getter/setter pair that decorators can fully control:

```typescript
function clamp(min: number, max: number) {
  return (
    target: ClassAccessorDecoratorTarget<unknown, number>,
    _context: ClassAccessorDecoratorContext
  ): ClassAccessorDecoratorResult<unknown, number> => ({
    set(this: unknown, value: number) {
      target.set.call(this, Math.max(min, Math.min(max, value)));
    },
  });
}

class Gauge {
  @clamp(0, 100)
  accessor level: number = 0;
}

const g = new Gauge();
g.level = 150;
console.log(g.level); // 100
g.level = -10;
console.log(g.level); // 0
```

Omitting `get` from the result object keeps the original getter — you only override what you need.

## Memoizing a method

Method decorators compose well with closures, making a memoize wrapper straightforward:

```typescript
function memoize<This, Args extends unknown[], Return>(
  target: (this: This, ...args: Args) => Return,
  _context: ClassMethodDecoratorContext
) {
  const cache = new Map<string, Return>();
  return function (this: This, ...args: Args): Return {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key)!;
    const result = target.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

class MathService {
  @memoize
  fibonacci(n: number): number {
    if (n <= 1) return n;
    return this.fibonacci(n - 1) + this.fibonacci(n - 2);
  }
}

const math = new MathService();
console.log(math.fibonacci(40)); // fast after first call
```

> The cache here is per-class, not per-instance. Each `new MathService()` shares the same map — fine for pure computations, worth noting for anything stateful.

## Running code after construction with `addInitializer`

Every context object exposes `addInitializer(fn)`. For instance-level decorators (methods, fields) it registers a callback that runs after the instance is fully constructed, with `this` bound to that instance:

```typescript
function validateOnInit(
  _: undefined,
  context: ClassFieldDecoratorContext<unknown, string>
) {
  context.addInitializer(function (this: unknown) {
    const value = context.access.get(this);
    if (!value) {
      throw new Error(`${String(context.name)} must not be empty`);
    }
  });
}

class Config {
  @validateOnInit
  apiUrl: string = '';
}

new Config(); // Error: apiUrl must not be empty
```

`context.access.get(instance)` is the standard way to read a decorated field without hardcoding its name as a string key.

## When to reach for decorators

Decorators pay off when the same cross-cutting concern — logging, timing, validation, retrying — appears across many methods or classes and would otherwise clutter the business logic with boilerplate. They are less appropriate for one-off behaviour that is clearer as a direct call. And they are inherently class-centric: in a pure-function codebase, a higher-order function is usually the simpler tool.
