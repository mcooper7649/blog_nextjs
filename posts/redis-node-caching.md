---
title: 'Redis with Node.js: Caching, Rate Limiting, and Pub/Sub'
date: '2026-12-14'
image: cover.jpg
excerpt: Use Redis to cache API responses, enforce rate limits, and fan out real-time messages — all without leaving your Node.js stack.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A glowing vermilion lightning bolt striking a stack of translucent blue memory chips arranged in a tower, surrounded by swirling data streams on a dark circuit-board surface'
---

Every serious Node.js backend eventually hits the same wall: a slow third-party API call that fires on every request, a login endpoint that gets hammered during a sale, or a notification that needs to reach a hundred connected clients at once. Redis handles all three patterns cleanly, and it integrates with Node.js in a few lines.

## What Redis Is

Redis (Remote Dictionary Server) is an in-memory data store. It is not a cache layer bolted onto a relational database — it is a standalone server that speaks a simple TCP protocol and stores keys mapped to values of several types: strings, hashes, lists, sets, sorted sets, and streams.

"In-memory" sounds fragile, but Redis supports persistence through RDB snapshots and AOF (append-only file) logs. For pure caching you can skip persistence entirely; for session storage you will usually want at least RDB snapshots.

## Running Redis with Docker

```yaml
# docker-compose.yml
services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: redis-server --save 60 1 --appendonly yes

volumes:
  redis_data:
```

```bash
docker compose up -d redis
```

That is a production-ready single-node setup: persistence on, data survives restarts.

## Connecting with ioredis

[ioredis](https://github.com/redis/ioredis) is the Node.js client used by most serious projects. It has TypeScript types built in, automatic reconnection, and native support for Redis Cluster and Sentinel.

```bash
npm install ioredis
```

Create a singleton so the connection pool is shared across your app:

```typescript
// lib/redis.ts
import Redis from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST ?? 'localhost',
  port: Number(process.env.REDIS_PORT ?? 6379),
  lazyConnect: true,
});

redis.on('error', (err) => console.error('[redis]', err.message));

export default redis;
```

`lazyConnect: true` means the socket is opened on the first command, not at import time — useful when the module loads before Redis is ready during cold starts.

## Caching API Responses

The classic pattern: check the cache first; if there is a miss, fetch from the origin, store the result, and return it.

```typescript
import redis from './lib/redis';

async function getUser(userId: string) {
  const key = `user:${userId}`;

  const cached = await redis.get(key);
  if (cached) {
    return JSON.parse(cached);
  }

  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

  // Cache for 60 seconds
  await redis.set(key, JSON.stringify(user), 'EX', 60);

  return user;
}
```

The `EX` option sets a TTL in seconds. When the key expires Redis removes it automatically — no background job needed.

### Cache Invalidation

When the user is updated, delete the cached key so the next read goes to the database:

```typescript
async function updateUser(userId: string, data: Partial<User>) {
  await db.query('UPDATE users SET name = $1 WHERE id = $2', [data.name, userId]);
  await redis.del(`user:${userId}`);
}
```

For a group of related keys (e.g. all pages of a paginated list) you can use a tag pattern. Store each key with a tag prefix, then delete by scanning:

```typescript
// Store with a tag prefix in the key name
await redis.set(`posts:page:${page}`, JSON.stringify(result), 'EX', 300);

// Invalidate all pages when any post changes
const keys = await redis.keys('posts:page:*');
if (keys.length) await redis.del(...keys);
```

> **Note:** `KEYS` does a full scan and blocks the server. For a large keyspace use `SCAN` instead — ioredis exposes it as `redis.scanStream()`.

## Rate Limiting

Redis's atomic `INCR` command makes rate limiting straightforward without a transaction lock:

```typescript
async function rateLimit(
  ip: string,
  limit = 100,
  windowSeconds = 60
): Promise<{ allowed: boolean; remaining: number }> {
  const key = `rate:${ip}`;

  const count = await redis.incr(key);

  if (count === 1) {
    // First request in this window — set expiry
    await redis.expire(key, windowSeconds);
  }

  return {
    allowed: count <= limit,
    remaining: Math.max(0, limit - count),
  };
}
```

Use it as Express middleware:

```typescript
app.use(async (req, res, next) => {
  const ip = req.ip ?? 'unknown';
  const { allowed, remaining } = await rateLimit(ip);

  res.setHeader('X-RateLimit-Remaining', remaining);

  if (!allowed) {
    return res.status(429).json({ error: 'Too many requests' });
  }

  next();
});
```

The key auto-expires at the end of each window, so the counter resets without any cleanup code.

## Pub/Sub

Redis Pub/Sub lets one process publish a message on a channel and any number of subscriber processes receive it instantly. This is useful for cache-busting notifications, live dashboards, and broadcasting events between microservices.

```typescript
// publisher.ts
import Redis from 'ioredis';
const pub = new Redis();

export async function notifyUserUpdate(userId: string) {
  await pub.publish('user:updated', JSON.stringify({ userId }));
}
```

```typescript
// subscriber.ts — run in a separate process or worker thread
import Redis from 'ioredis';
const sub = new Redis();

sub.subscribe('user:updated', (err) => {
  if (err) throw err;
  console.log('Subscribed to user:updated');
});

sub.on('message', (channel, message) => {
  const { userId } = JSON.parse(message);
  console.log(`User ${userId} was updated — invalidate local cache`);
  localCache.delete(userId);
});
```

A subscribed ioredis connection is in subscriber mode and cannot issue regular commands. Use a **separate `Redis` instance** for publishing and for subscribing, as shown above.

## When to Reach for Redis

| Situation | Redis pattern |
|---|---|
| Expensive DB query hit on every request | String cache with TTL |
| Session storage across multiple Node processes | Hash or string per session ID |
| Login or SMS endpoint protection | INCR + EXPIRE rate limit |
| Fan-out notifications to microservices | Pub/Sub |
| Job queue with priority | Sorted Set or Redis Streams |
| Leaderboard | Sorted Set with ZADD/ZRANGE |

Redis is not a replacement for a relational database. It is a companion: keep your source of truth in Postgres, and use Redis for reads that need to be fast and operations that need to be atomic across concurrent requests.

## Next Steps

The [ioredis documentation](https://github.com/redis/ioredis) covers Cluster, Sentinel, Lua scripts, and pipeline batching. For self-hosted Redis alongside your other services, the Docker Compose setup here fits neatly into the patterns from the [Self-Hosting a Homelab with Docker Compose](/posts/self-hosting-homelab-docker-compose) post.
