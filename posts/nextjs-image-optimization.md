---
title: 'next/image Deep Dive: Sizes, Remote Images, and Blur Placeholders'
date: '2027-01-01'
image: cover.jpg
excerpt: How next/image actually works — on-demand resizing, the sizes prop, fill mode, remotePatterns, blur placeholders, and the config options that control the image cache.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A wooden craftsman sizing a single large stone tablet into several smaller tablets on a workbench, with one vermilion tablet set apart at the front'
---

Images are usually the heaviest thing on a page, and they are the most common cause of a slow Largest Contentful Paint and of layout shift. The `next/image` component tackles both, but only if you understand what it does for you and what it expects from you.

This post goes beyond "swap `<img>` for `<Image>`". It covers how the optimizer works, how to use `sizes` correctly, how to handle remote images safely, and how to add blur placeholders. Examples target Next.js 14 and work in both the Pages Router and the App Router.

## What the Component Does

When you render `<Image>`, Next.js:

1. Generates a `srcset` of several widths so the browser can pick an appropriately sized file.
2. Serves each width from `/_next/image?url=...&w=...&q=...`, resizing and re-encoding **on demand** the first time it is requested, then caching the result.
3. Negotiates the format from the request's `Accept` header. By default that means WebP when the browser supports it, otherwise the original format.
4. Lazy-loads the image by default.
5. Writes `width` and `height` onto the element so the browser can reserve space before the file arrives, which prevents layout shift.

The resizing happens on the server that runs `next start` (or on your host's image service), not at build time. That is why `next export`-style static hosting needs a custom loader or `unoptimized`.

## Local Images: Use Static Imports

For files inside your project, import them. Next.js reads the file's dimensions at build time, so you do not pass `width` and `height` yourself:

```jsx
import Image from 'next/image';
import hero from '../public/images/hero.jpg';

export default function Hero() {
  return <Image src={hero} alt="A dojo at sunrise" priority />;
}
```

Static imports also enable automatic blur placeholders (see below). Always write a meaningful `alt`; use `alt=""` for purely decorative images.

## Remote Images Need an Allowlist

If `src` is a URL string pointing at another host, Next.js refuses to optimize it until you allow that host. Otherwise anyone could use your server as a free image resizer. Configure `remotePatterns` in `next.config.js`:

```js
/** @type {import('next').NextConfig} */
module.exports = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.example.com',
        pathname: '/uploads/**',
      },
    ],
  },
};
```

Be as specific as you can with `hostname` and `pathname`. The older `images.domains` option still works but matches a whole hostname with no path or protocol control, so `remotePatterns` is the better choice.

Remote images have no known dimensions, so you must supply `width` and `height` (the intrinsic size or at least the correct aspect ratio), or use `fill`:

```jsx
<Image
  src="https://images.example.com/uploads/team.jpg"
  alt="The team"
  width={1200}
  height={800}
/>
```

## The `sizes` Prop Is Where the Savings Are

`width` and `height` tell the browser the aspect ratio. They do **not** tell it how wide the image will be rendered. If you omit `sizes`, the browser assumes the image may be as wide as the viewport, and Next.js generates a 1x/2x `srcset` based on the `width` you passed.

Once you give `sizes`, Next.js generates a full width-based `srcset` and the browser picks the smallest file that fits the slot. For a card grid that is one column on phones, two on tablets, and three on desktop:

```jsx
<Image
  src={post.cover}
  alt={post.title}
  width={800}
  height={450}
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
/>
```

A phone with a 390px-wide viewport now downloads a file close to that width rather than the 800px original. If an image is really full-bleed, `sizes="100vw"` is correct. If it sits in a fixed 300px column, say so: `sizes="300px"`.

## `fill` for Unknown or Fluid Dimensions

When the container controls the size, use `fill`. The image is absolutely positioned to cover its nearest positioned ancestor, so that parent needs `position: relative` (or `absolute`/`fixed`) and a size:

```jsx
<div style={{ position: 'relative', aspectRatio: '16 / 9' }}>
  <Image
    src={post.cover}
    alt={post.title}
    fill
    sizes="(max-width: 768px) 100vw, 50vw"
    style={{ objectFit: 'cover' }}
  />
</div>
```

With `fill`, `sizes` matters even more, because without it the browser assumes `100vw`. Control cropping with CSS `object-fit`, passed through `style` or a class name.

## Blur Placeholders

A blurred preview avoids a blank hole while the real image loads. For a **static import**, it is a single prop and Next.js generates the tiny blurred image for you:

```jsx
<Image src={hero} alt="" placeholder="blur" />
```

For a **remote** image or a dynamic path, you must provide `blurDataURL` yourself, a base64-encoded data URL of a very small image (around 10px wide is plenty):

```jsx
<Image
  src="https://images.example.com/uploads/team.jpg"
  alt="The team"
  width={1200}
  height={800}
  placeholder="blur"
  blurDataURL="data:image/jpeg;base64,/9j/4AAQSkZJRg..."
/>
```

You can generate that string at build or upload time with an image library such as `sharp`, and store it alongside the image URL in your database or frontmatter.

## `priority`: Only for the LCP Image

Images are lazy by default. For the image that is your Largest Contentful Paint element, usually a hero above the fold, add `priority` so it loads eagerly and is preloaded:

```jsx
<Image src={hero} alt="" priority />
```

Use it sparingly. Marking many images as priority defeats the purpose, because they all compete for bandwidth at the start. (In recent Next.js versions this prop is being superseded by a newer preload API, so check the docs for the version you run.)

## Config That Affects Output

A few `images` options in `next.config.js` are worth knowing:

```js
module.exports = {
  images: {
    formats: ['image/avif', 'image/webp'],
    minimumCacheTTL: 60 * 60 * 24 * 30, // 30 days, in seconds
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256],
  },
};
```

- **`formats`** defaults to `['image/webp']`. Adding `'image/avif'` first lets supporting browsers receive AVIF, which is usually smaller but slower to encode on the first request.
- **`minimumCacheTTL`** sets how long optimized images stay cached. The default is short, so raise it for images that rarely change. Change the file name when the content changes.
- **`deviceSizes`** and **`imageSizes`** are the widths the optimizer may generate. Fewer entries means fewer cached variants. Only trim them if you know your layouts.

Per image, `quality` ranges from 1 to 100 and defaults to 75. Going lower than you think is often fine for photos; check a few real images before settling on a value.

## When to Opt Out

Pass `unoptimized` for images that should be served as-is, for example an SVG or a tiny icon where resizing adds nothing:

```jsx
<Image src="/logo.svg" alt="Logo" width={120} height={32} unoptimized />
```

If your host already optimizes images, or you deploy to static hosting, you can also set a custom `loader` function or set `images.unoptimized: true` globally.

## Checklist

- Static-import local images; give remote images `width`/`height` or `fill`.
- Allow remote hosts with narrow `remotePatterns`.
- Always set `sizes` for responsive layouts and for anything using `fill`.
- Add `priority` to the LCP image only.
- Use `placeholder="blur"` (with `blurDataURL` for remote images) to soften loading.
- Raise `minimumCacheTTL` for stable assets and consider AVIF in `formats`.

Open your browser's network panel, filter by images, and compare the downloaded size before and after adding `sizes`. It is one of the quickest performance wins in a Next.js app.

## Further Reading

- [Core Web Vitals in Next.js: Measuring and Fixing What Actually Matters](/posts/nextjs-core-web-vitals)
- [Next.js official Image component docs](https://nextjs.org/docs/app/api-reference/components/image)
