---
title: 'TIL: Intl.ListFormat — "A, B, and C" Without Hand-Rolled Joins'
date: '2026-12-24'
image: cover.jpg
excerpt: Intl.ListFormat joins an array into a natural, localized sentence fragment like "red, green, and blue". It is built into every modern browser and Node.js, so you can delete the join-and-replace helper.
isFeatured: false
belt: white
coverPending: true
coverPrompt: 'A row of wooden beads of different sizes threaded on one string, with the last bead painted vermilion, resting on a plain wooden table'
---

Turning `['red', 'green', 'blue']` into "red, green, and blue" usually means a helper full of `slice`, `join`, and special cases for one or two items. The platform has this built in: `Intl.ListFormat`.

## The basics

```js
const list = new Intl.ListFormat('en', { style: 'long', type: 'conjunction' });

list.format(['red', 'green', 'blue']); // "red, green, and blue"
list.format(['red', 'green']);         // "red and green"
list.format(['red']);                  // "red"
list.format([]);                       // ""
```

The one-item, two-item, and empty cases are handled for you.

## Disjunctions and units

`type` controls the connecting word:

```js
const or = new Intl.ListFormat('en', { type: 'disjunction' });
or.format(['npm', 'pnpm', 'yarn']); // "npm, pnpm, or yarn"

const unit = new Intl.ListFormat('en', { type: 'unit', style: 'narrow' });
unit.format(['5 lb', '12 oz']); // "5 lb 12 oz"
```

- `conjunction` — "and"
- `disjunction` — "or"
- `unit` — no connecting word, for values like measurements

`style` can be `long` (default), `short`, or `narrow`. The `short` and `narrow` styles shorten the connector where the locale allows, for example "A, B, & C" in short English.

## It respects the locale

This is where a hand-rolled helper falls down. Other languages use different words, and their punctuation rules differ too:

```js
new Intl.ListFormat('es', { type: 'conjunction' }).format(['rojo', 'verde', 'azul']);
// "rojo, verde y azul"

new Intl.ListFormat('de').format(['Rot', 'Grün', 'Blau']);
// "Rot, Grün und Blau"
```

Notice that English puts a comma before "and" (the Oxford comma) in `en` and `en-US`, while Spanish and German do not. `en-GB` omits it. You get the right answer per locale without maintaining that table yourself.

## Using it in React

Create the formatter once, outside the render path, since constructing `Intl` objects is comparatively expensive:

```jsx
const tagList = new Intl.ListFormat('en', { type: 'conjunction' });

function Tags({ tags }) {
  return <p>Tagged: {tagList.format(tags)}</p>;
}
```

If you need to style individual items, use `formatToParts()`. It returns an array of `{ type, value }` objects where `type` is either `"element"` or `"literal"`:

```jsx
function TagParts({ tags }) {
  return (
    <p>
      {tagList.formatToParts(tags).map((part, i) =>
        part.type === 'element' ? <strong key={i}>{part.value}</strong> : part.value
      )}
    </p>
  );
}
```

## Support

| Environment | Support |
|---|---|
| Chrome / Edge | 72+ |
| Firefox | 78+ |
| Safari | 14.1+ |
| Node.js | 12+ (full locale data from 13) |

It has been available across all major browsers since 2020, so no polyfill is needed for current targets.

## Takeaway

If you are about to write `items.slice(0, -1).join(', ') + ' and ' + items.at(-1)`, reach for `Intl.ListFormat` instead. It is shorter, handles edge cases, and gets other locales right. It pairs well with [`Intl.RelativeTimeFormat`](/posts/til-intl-relative-time-format) for building localized UI text without extra dependencies.
