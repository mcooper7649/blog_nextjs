---
title: 'TIL: Array.prototype.at() — Negative Indexes Without arr[arr.length - 1]'
date: '2026-12-31'
image: cover.jpg
excerpt: .at() accepts negative indexes, so arr.at(-1) returns the last element. It works on arrays, strings, and typed arrays, and it removes a whole class of length-minus-one bugs.
isFeatured: false
belt: white
coverPending: true
coverPrompt: 'A long row of wooden mailboxes on a post where the very last mailbox on the right has a bright vermilion flag raised'
---

Grabbing the last item of an array in JavaScript has always meant repeating yourself:

```js
const items = ['a', 'b', 'c'];
const last = items[items.length - 1]; // "c"
```

`Array.prototype.at()` takes a negative index and counts from the end instead.

## The basics

```js
const items = ['a', 'b', 'c', 'd'];

items.at(0);   // "a"
items.at(1);   // "b"
items.at(-1);  // "d"  (last)
items.at(-2);  // "c"  (second to last)
items.at(10);  // undefined
items.at(-10); // undefined
```

Positive indexes behave exactly like bracket access. Out-of-range indexes return `undefined` rather than throwing.

## Why it beats `arr[arr.length - 1]`

The old form needs the array to be a named variable, because you reference it twice. That gets awkward when the array is the result of an expression:

```js
// Before: needs a temporary variable
const parts = path.split('/');
const file = parts[parts.length - 1];

// After: chains directly
const file = path.split('/').at(-1);
```

```js
// Most recent entry from a sorted copy, no temp variable
const newest = posts.toSorted((a, b) => a.date.localeCompare(b.date)).at(-1);
```

It also avoids a subtle trap. With bracket access, an empty array gives `arr[-1]`, which is `undefined`, so it happens to work. But `arr[arr.length - 1]` and `arr[-1]` are different things: `arr[-1]` is a property lookup for the string key `"-1"`, not "the last item". `.at()` makes the intent explicit.

## It works on strings and typed arrays too

```js
'hello'.at(-1); // "o"

const bytes = new Uint8Array([1, 2, 3]);
bytes.at(-1); // 3
```

`String.prototype.at()` indexes by UTF-16 code unit, the same as `charAt()` and bracket access, so a character outside the Basic Multilingual Plane (like many emoji) is two units and `.at()` will return half of it. Use `Array.from(str).at(-1)` or `[...str].at(-1)` if you need the last full character.

## Non-integer arguments

The argument is converted to an integer by truncating toward zero, and `NaN` becomes `0`:

```js
[10, 20, 30].at(1.9);       // 20
[10, 20, 30].at(-1.9);      // 30
[10, 20, 30].at(NaN);       // 10
[10, 20, 30].at(undefined); // 10
```

That last one is worth remembering: a missing argument means index `0`, not "nothing".

## Practical patterns

Peek at the top of a stack:

```js
const stack = [];
stack.push('a', 'b');
stack.at(-1); // "b" (peek, without popping)
```

Get the final breadcrumb or URL segment:

```js
const slug = new URL(location.href).pathname.split('/').filter(Boolean).at(-1);
```

Compare a value with the previous one:

```js
const history = [1, 4, 9];
const changed = history.at(-1) !== history.at(-2);
```

## Things to know

- `.at()` is read-only. To assign to the last item you still need `arr[arr.length - 1] = value`.
- It is part of ES2022. It is available in current versions of Chrome, Firefox, Safari, and Edge, and in Node.js 16.6 and later.
- For TypeScript, set `lib` or `target` to `es2022` or newer. The return type includes `undefined`, so the compiler makes you handle the empty-array case:

```ts
const nums: number[] = [];
const last = nums.at(-1); // number | undefined
```

That last point is the real win: where `arr[arr.length - 1]` is typed as plain `number` unless `noUncheckedIndexedAccess` is on, `.at()` always tells the truth about the empty case.
