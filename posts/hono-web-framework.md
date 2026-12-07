---
title: 'Hono: A Web Framework That Runs Anywhere You Deploy'
date: '2026-12-07'
image: cover.jpg
excerpt: Hono is a lightweight, TypeScript-first web framework built on the Fetch API — it runs on Node.js, Bun, Cloudflare Workers, and anywhere else that speaks web standards.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A glowing vermilion paper lantern hanging above a weathered wooden signpost with many directional arrows pointing different ways, at twilight on a misty mountain path'
---

If you have written a backend in Express, you know the drill: add `@types/express`, configure body-parser, fight TypeScript for the tenth time over `req.body`, and discover that none of it runs on Cloudflare Workers or Bun's native HTTP server.

[Hono](https://hono.dev) solves this by building on the **Fetch API** — the same `Request`/`Response` interface your browser uses. Because it speaks web standards, the same app runs on Node.js, Bun, Deno, Cloudflare Workers, AWS Lambda, and more, with no adapter hacks. It is also tiny (under 14 kB) and has zero external dependencies at its core.

## Setup

**With Bun:**

```bash
bun add hono
```

**With Node.js:**

```bash
npm install hono @hono/node-server
```

## Your first Hono app

```typescript
// src/index.ts
import { Hono } from 'hono'

const app = new Hono()

app.get('/', (c) => c.text('Hello, World!'))

app.get('/hello/:name', (c) => {
  const name = c.req.param('name')
  return c.json({ message: `Hello, ${name}!` })
})

export default app // Bun: `bun run src/index.ts`
```

The `c` parameter is Hono's **context** object. It carries the request (`c.req`), lets you build responses (`c.json()`, `c.text()`, `c.html()`), and stores per-request state (`c.set` / `c.get`).

**Running on Node.js** requires the adapter:

```typescript
import { serve } from '@hono/node-server'
import { Hono } from 'hono'

const app = new Hono()
app.get('/', (c) => c.text('Hello from Node!'))

serve({ fetch: app.fetch, port: 3000 }, (info) => {
  console.log(`Listening on http://localhost:${info.port}`)
})
```

Notice that the adapter just calls `app.fetch` — the same interface as a Cloudflare Worker's `fetch` export. The app code is identical regardless of runtime.

## Reading request data

```typescript
app.get('/search', (c) => {
  const q = c.req.query('q') // ?q=hono
  return c.json({ query: q ?? '' })
})

app.post('/users', async (c) => {
  const body = await c.req.json<{ name: string; email: string }>()
  // body is typed, but not yet validated
  return c.json({ created: body }, 201)
})
```

Path params, query params, and JSON bodies are all first-class citizens with clean, typed methods.

## Middleware

Hono ships built-in middleware for the most common needs:

```typescript
import { logger } from 'hono/logger'
import { cors } from 'hono/cors'
import { prettyJSON } from 'hono/pretty-json'

const app = new Hono()

app.use(logger())           // request/response logging
app.use('/api/*', cors())   // CORS only on /api routes
app.use(prettyJSON())       // indent JSON in development
```

You can write your own middleware with the same `(c, next) => void` signature:

```typescript
app.use('/admin/*', async (c, next) => {
  const token = c.req.header('Authorization')
  if (token !== `Bearer ${process.env.ADMIN_TOKEN}`) {
    return c.json({ error: 'Unauthorized' }, 401)
  }
  await next()
})
```

Call `next()` to continue down the chain; return a response without calling it to short-circuit.

## Input validation with Zod

For validated, fully typed request bodies install the validator package:

```bash
bun add @hono/zod-validator zod
# or: npm install @hono/zod-validator zod
```

```typescript
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

const createUserSchema = z.object({
  name: z.string().min(1),
  email: z.string().email(),
  age: z.number().int().min(0).optional(),
})

app.post(
  '/users',
  zValidator('json', createUserSchema),
  async (c) => {
    const data = c.req.valid('json')
    // data: { name: string; email: string; age?: number }
    // TypeScript knows the shape; invalid input returns 400 automatically
    return c.json({ id: crypto.randomUUID(), ...data }, 201)
  }
)
```

`c.req.valid('json')` returns the parsed, narrowed type. If the request body fails the schema, Hono returns a `400` before your handler ever runs.

## Route grouping

Large apps split routes across files using `app.route()`:

```typescript
// src/routes/posts.ts
import { Hono } from 'hono'

const posts = new Hono()

posts.get('/', (c) => c.json({ posts: [] }))
posts.get('/:id', (c) => c.json({ id: c.req.param('id') }))
posts.post('/', async (c) => {
  const body = await c.req.json()
  return c.json({ created: body }, 201)
})

export default posts
```

```typescript
// src/index.ts
import { Hono } from 'hono'
import posts from './routes/posts'

const app = new Hono()
app.route('/api/posts', posts)

export default app
```

Each sub-app has its own middleware scope, so you can apply auth only to `/api/admin` without affecting public routes.

## Error handling

Hono has a built-in `onError` hook that keeps error responses consistent:

```typescript
app.onError((err, c) => {
  console.error(err)
  return c.json({ error: err.message }, 500)
})

app.notFound((c) => c.json({ error: 'Not found' }, 404))
```

## Hono vs Express

| | Hono | Express |
|---|---|---|
| Runs on edge/serverless | Yes | No (Node-only) |
| TypeScript out of the box | Yes | Via `@types/express` |
| Bundle size | ~14 kB | ~200+ kB |
| Middleware ecosystem | Growing | Vast |
| Body parsing | Built in | Separate package |

The Express ecosystem is enormous and battle-tested. If you are running a traditional Node.js server and already have Express working well, there is no urgent reason to switch. Where Hono shines is **new projects** — especially anything destined for Cloudflare Workers, Bun, or any runtime that is not strictly Node.js — and anywhere you want TypeScript to feel native from the first line.

The fact that the same `app.fetch` function is a valid Cloudflare Worker export, a Bun entry point, and an `@hono/node-server` argument means you get genuine portability without framework-level adapters or conditional code paths.
