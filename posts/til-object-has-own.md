---
title: 'TIL: Object.hasOwn() — The Safe Way to Check Own Properties'
date: '2026-12-17'
image: cover.jpg
excerpt: ES2022 Object.hasOwn() replaces the awkward Object.prototype.hasOwnProperty.call() pattern with a clean, unshadowable static method.
isFeatured: false
belt: white
coverPending: true
coverPrompt: 'A row of antique brass mail slots embedded in a stone wall, the leftmost slot painted vermilion and stamped with a keyhole symbol, dusty afternoon light streaming through a narrow window.'
---

The classic way to safely check whether an object has an own property (not inherited from its prototype) looks like this:

```js
Object.prototype.hasOwnProperty.call(obj, 'key')
```

It works, but it is a lot to type and confusing to scan. `Object.hasOwn()` is the ES2022 static method that replaces it.

## The new API

```js
const user = { name: 'Alice', age: 30 };

Object.hasOwn(user, 'name');      // true
Object.hasOwn(user, 'toString');  // false — inherited, not own
```

It returns `true` only when the property lives directly on the object itself.

## Why not just call `.hasOwnProperty()`?

Two edge cases break the method form.

**1. Prototype-less objects.** `Object.create(null)` is a common pattern for dictionaries and caches that deliberately avoid prototype pollution. Those objects have no `.hasOwnProperty` method at all:

```js
const cache = Object.create(null);
cache.foo = 1;

cache.hasOwnProperty('foo');   // TypeError: not a function
Object.hasOwn(cache, 'foo');   // true ✓
```

**2. Shadowed `hasOwnProperty`.** A regular object can override the method with its own property of the same name:

```js
const tricky = { hasOwnProperty: () => false };
tricky.hasOwnProperty('anything');       // always false — wrong
Object.hasOwn(tricky, 'hasOwnProperty'); // true ✓
```

Because `Object.hasOwn` is a static method, it cannot be shadowed by instance properties.

## TypeScript

TypeScript ships `Object.hasOwn` in `lib.es2022.object.d.ts`. Enable it by setting `"lib": ["ES2022"]` (or later) in `tsconfig.json`, or by setting `"target": "ES2022"`.

The signature is:

```ts
// from lib.es2022.object.d.ts
interface ObjectConstructor {
  hasOwn(o: object, v: PropertyKey): boolean;
}
```

A common place it shines is working with prototype-less maps where `in` would also match inherited properties if the object had a prototype, but you want strictly own-property checks:

```ts
function getOwn(
  obj: Record<PropertyKey, unknown>,
  key: string
): unknown | undefined {
  return Object.hasOwn(obj, key) ? obj[key] : undefined;
}
```

For narrowing a union type to confirm a property exists, `key in obj` remains the idiomatic TypeScript guard — but reach for `Object.hasOwn` whenever you specifically need to exclude inherited properties.

## Browser and Node support

| Environment | Supported since |
|---|---|
| Chrome | 93 |
| Firefox | 92 |
| Safari | 15.4 |
| Edge | 93 |
| Node.js | 16.9 |

Broad modern coverage. No polyfill needed in any project targeting current browsers or Node 18+.

---

Simple rule: reach for `Object.hasOwn(obj, key)` wherever you used to write `Object.prototype.hasOwnProperty.call(obj, key)`. Shorter, safer, and impossible to accidentally shadow.
