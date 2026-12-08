---
title: 'TIL: Iterator Helpers — Lazy map, filter, and take on Any Iterator'
date: '2026-12-08'
image: cover.jpg
excerpt: ES2025 adds built-in map, filter, take, drop, flatMap, and more directly on iterators — no intermediate arrays needed.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A glass laboratory flask with glowing amber chain links falling through it, each link filtering tiny colored particles into a tidy pile below, the flask resting on a vermilion stone bench.'
---

Iterators power `for...of` loops, `Array.from()`, and destructuring in JavaScript — but to transform one you had to convert it to an array first. ES2025 ships **iterator helpers**: a suite of lazy, chainable methods built directly into the iterator protocol.

## What landed

The new methods live on `Iterator.prototype`, so they work on any built-in iterator: array iterators, `Map`/`Set` iterators, generator return values, and anything implementing the iterator protocol.

```js
const result = [1, 2, 3, 4, 5, 6]
  .values()
  .filter(n => n % 2 === 0)
  .map(n => n * 10)
  .take(2)
  .toArray();

console.log(result); // [20, 40]
```

The chain is **lazy**: nothing runs until `.toArray()` (or another consuming method) is called. No intermediate arrays are allocated between steps.

## The full set

| Method | Description |
|--------|-------------|
| `.map(fn)` | Transform each value |
| `.filter(fn)` | Keep values that pass the predicate |
| `.take(n)` | Stop after `n` values |
| `.drop(n)` | Skip the first `n` values |
| `.flatMap(fn)` | Map then flatten one level |
| `.forEach(fn)` | Consume and run a side effect |
| `.reduce(fn, init)` | Fold to a single value |
| `.toArray()` | Collect into an array |
| `.some(fn)` | Short-circuits `true` if any value matches |
| `.every(fn)` | Short-circuits `false` if any value fails |
| `.find(fn)` | Return the first matching value |

## Why generators benefit the most

Generators produce values lazily — materializing them into an array before filtering defeats the purpose. Iterator helpers let you stay lazy all the way through:

```js
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

const firstTenEvenSquares = naturals()
  .filter(n => n % 2 === 0)
  .map(n => n ** 2)
  .take(10)
  .toArray();

// [4, 16, 36, 64, 100, 144, 196, 256, 324, 400]
```

## `Iterator.from()` for plain iterables

If you have an iterable object (not already an iterator), wrap it with `Iterator.from()`:

```js
const unique = Iterator.from(new Set(['a', 'b', 'c', 'b', 'a']))
  .map(s => s.toUpperCase())
  .toArray();

console.log(unique); // ['A', 'B', 'C']
```

## Support (December 2026)

| Environment | Available since |
|-------------|----------------|
| Chrome / Edge | 122 |
| Firefox | 131 |
| Safari | 17.4 |
| Node.js | 22.0 |
| Deno | 1.42 |

No polyfill is needed for modern targets. For older support, [core-js](https://github.com/zloirock/core-js) ships iterator helpers as a ponyfill.
