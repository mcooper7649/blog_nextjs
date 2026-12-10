---
title: 'TIL: Array.fromAsync() — Collect an Async Iterable Into an Array'
date: '2026-12-10'
image: cover.jpg
excerpt: Array.fromAsync() is the async sibling of Array.from(). It accepts async iterables, await each value, and resolves to a plain array — no for-await loop required.
isFeatured: false
belt: yellow
coverPending: true
coverPrompt: 'A cascade of water droplets falling one by one into a vermilion ceramic bowl on a stone surface, each droplet arriving in sequence to form a small pool'
---

ES2024 added a small but handy static method: `Array.fromAsync()`.

## The problem it solves

Turning an async iterable into an array today looks like this:

```js
const results = [];
for await (const item of asyncIterable) {
  results.push(item);
}
```

It works, but it is four lines of boilerplate for a single conceptual operation. `Array.fromAsync` collapses it to one:

```js
const results = await Array.fromAsync(asyncIterable);
```

## Signature

```ts
Array.fromAsync<T>(
  asyncIterable: AsyncIterable<T> | Iterable<T | Promise<T>>,
  mapFn?: (value: T, index: number) => unknown,
  thisArg?: unknown
): Promise<T[]>
```

It returns a `Promise` that resolves to an array once every value has been awaited.

## Async generators

The most common use case is draining an async generator:

```js
async function* paginate(url) {
  let next = url;
  while (next) {
    const res = await fetch(next);
    const json = await res.json();
    yield* json.items;
    next = json.nextPage ?? null;
  }
}

const allItems = await Array.fromAsync(paginate('/api/items'));
```

No accumulator variable, no explicit loop.

## The optional mapFn can be async

Just like `Array.from`, a second argument transforms each value. Unlike `Array.from`, the mapping function can itself be `async`:

```js
const slugs = ['react-hooks', 'next-app-router', 'zod'];

const posts = await Array.fromAsync(slugs, async (slug) => {
  const res = await fetch(`/api/posts/${slug}`);
  return res.json();
});
// posts is Post[] — each fetch was awaited in order
```

Values are processed **sequentially** — not in parallel. For parallel fetches, `Promise.all` is still the right tool.

## Works with sync iterables of Promises too

`Array.fromAsync` also accepts a sync iterable whose values are Promises. This covers the common pattern of a pre-built array of pending fetches:

```js
const fetches = ids.map(id => fetch(`/api/${id}`).then(r => r.json()));
const records = await Array.fromAsync(fetches);
// all fetches started concurrently when .map() ran;
// Array.fromAsync collects the results in index order
```

## Support

| Environment | Since |
|-------------|-------|
| Node.js | 22.0.0 |
| Chrome | 121 |
| Firefox | 115 |
| Safari | 17.2 |

For older environments, the `array.from.async` package on npm provides a faithful polyfill, or you can drop in a one-liner:

```js
if (!Array.fromAsync) {
  Array.fromAsync = async (iter, mapFn) => {
    const result = [];
    let i = 0;
    for await (const v of iter) result.push(mapFn ? await mapFn(v, i++) : v);
    return result;
  };
}
```

## When to reach for it

Use `Array.fromAsync` whenever you need a plain array and your source is an async iterable — a generator that pages through an API, a database cursor, a `ReadableStream`, or Node's `readline` interface. It signals intent clearly: _"collect everything from this async source into an array."_
