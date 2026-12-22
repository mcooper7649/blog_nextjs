---
title: 'TIL: Intl.RelativeTimeFormat — "3 Days Ago" Without moment.js'
date: '2026-12-22'
image: cover.jpg
excerpt: Intl.RelativeTimeFormat turns numbers into localized phrases like "yesterday" or "in 2 hours". It is built into every modern browser and Node.js, so you can drop the date library.
isFeatured: false
belt: yellow
coverPending: true
coverPrompt: 'A weathered stone sundial beside a stack of small wooden hourglasses, with one hourglass sand painted vermilion'
---

Showing "3 days ago" in a UI usually means pulling in a date library or hand-rolling a pile of `if` statements. The platform already has this: `Intl.RelativeTimeFormat`.

## The basics

```js
const rtf = new Intl.RelativeTimeFormat('en');

rtf.format(-3, 'day');   // "3 days ago"
rtf.format(2, 'hour');   // "in 2 hours"
rtf.format(-1, 'month'); // "1 month ago"
```

You pass a number and a unit. Negative numbers are the past, positive numbers are the future. Supported units are `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter` and `year` (plural forms like `days` work too).

## numeric: 'auto' for natural phrasing

By default the output is always numeric. Set `numeric: 'auto'` and common cases become words:

```js
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'auto' });

rtf.format(-1, 'day');  // "yesterday"
rtf.format(0, 'day');   // "today"
rtf.format(1, 'day');   // "tomorrow"
rtf.format(-1, 'year'); // "last year"
rtf.format(2, 'day');   // "in 2 days"
```

## Localization is free

The same call works in other locales, with correct grammar and plural rules:

```js
new Intl.RelativeTimeFormat('es', { numeric: 'auto' }).format(-1, 'day'); // "ayer"
new Intl.RelativeTimeFormat('de').format(3, 'week');                       // "in 3 Wochen"
```

## Style

The `style` option accepts `'long'` (default), `'short'` or `'narrow'`. The short and narrow styles abbreviate units where the locale has an abbreviation, which is handy for tight layouts like cards and tables.

```js
new Intl.RelativeTimeFormat('en', { style: 'short' }).format(-3, 'month');
```

The exact abbreviation is locale data, so don't hardcode what you expect to see in tests.

## The catch: it doesn't pick the unit

`Intl.RelativeTimeFormat` only formats. It does not decide whether a gap should be shown in minutes or days. You write that part, and it is short:

```js
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'auto' });

const UNITS = [
  ['year', 365 * 24 * 60 * 60 * 1000],
  ['month', 30 * 24 * 60 * 60 * 1000],
  ['week', 7 * 24 * 60 * 60 * 1000],
  ['day', 24 * 60 * 60 * 1000],
  ['hour', 60 * 60 * 1000],
  ['minute', 60 * 1000],
];

export function timeAgo(date, now = Date.now()) {
  const diff = new Date(date).getTime() - now; // negative = past

  for (const [unit, ms] of UNITS) {
    if (Math.abs(diff) >= ms) {
      return rtf.format(Math.trunc(diff / ms), unit);
    }
  }
  return rtf.format(Math.trunc(diff / 1000), 'second');
}

timeAgo(Date.now() - 2 * 60 * 60 * 1000); // "2 hours ago"
timeAgo(Date.now() - 36 * 60 * 60 * 1000); // "yesterday"
```

The month and year lengths here are approximations, which is fine for "about how long ago" labels. If you need calendar-exact differences, compute them from the date fields instead.

## Use it in React

Create the formatter once, outside the component. Constructing `Intl` objects is comparatively expensive, so don't do it on every render.

```jsx
const rtf = new Intl.RelativeTimeFormat('en', { numeric: 'auto' });

function CommentAge({ createdAt }) {
  return <time dateTime={createdAt}>{timeAgo(createdAt)}</time>;
}
```

If the page is server-rendered, the server and client can disagree about "now" and cause a hydration mismatch. Either render the absolute date on the server and swap to the relative one after mount, or add `suppressHydrationWarning` to the `<time>` element.

## Support

`Intl.RelativeTimeFormat` has been available in all major browsers since 2020 and in Node.js 12+. Node ships with full ICU data by default in current releases, so non-English locales work out of the box.

## Takeaway

For "x ago" labels, `Intl.RelativeTimeFormat` plus a ten-line unit picker replaces a whole date library and gives you localization for free.
