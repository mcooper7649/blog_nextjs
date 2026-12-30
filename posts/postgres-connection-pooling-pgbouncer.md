---
title: 'PostgreSQL Connection Pooling: node-postgres Pool and PgBouncer'
date: '2026-12-30'
image: cover.jpg
excerpt: Why Postgres runs out of connections, how to use pg.Pool correctly in Node.js, and when to put PgBouncer in front of the database. Includes a Docker Compose setup.
isFeatured: false
belt: brown
coverPending: true
coverPrompt: 'A stone elephant standing at a small wooden toll gate letting only a few travelers through at a time into a hall of filing drawers, with one vermilion lantern hanging over the gate'
---

Every PostgreSQL connection is expensive. The server forks a dedicated backend process for each client connection, and each one holds memory and a slot in a fixed table. The limit is the `max_connections` setting, which defaults to 100. Hit it and new clients get this:

```
FATAL: sorry, too many clients already
```

The fix is almost never "raise `max_connections`". It is to stop opening so many connections in the first place. That is what connection pooling does: a small set of long-lived connections is shared among many short-lived requests.

## Level 1: Use a Pool in Your App

With [node-postgres](https://node-postgres.com) (`pg`), `Client` is a single connection and `Pool` is a managed set of them. In a server you want the pool, created once at module scope.

```js
// db.js
import pg from 'pg';

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 10,                       // upper bound on connections from this process
  idleTimeoutMillis: 30_000,     // close connections idle this long
  connectionTimeoutMillis: 5_000 // fail instead of waiting forever for a free one
});

// An idle client can error (e.g. the server restarts). Without a listener,
// that error is emitted on the pool and can crash the process.
pool.on('error', (err) => {
  console.error('Unexpected error on idle client', err);
});
```

For single statements, call `pool.query()`. It checks a client out, runs the query, and returns it automatically:

```js
import { pool } from './db.js';

export async function getUser(id) {
  const { rows } = await pool.query('SELECT id, email FROM users WHERE id = $1', [id]);
  return rows[0];
}
```

### Transactions need one client

A transaction must run on a single connection, so you cannot use `pool.query()` for it: consecutive calls may land on different connections. Check a client out explicitly and always release it:

```js
export async function transfer(fromId, toId, amount) {
  const client = await pool.connect();
  try {
    await client.query('BEGIN');
    await client.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, fromId]);
    await client.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, toId]);
    await client.query('COMMIT');
  } catch (err) {
    await client.query('ROLLBACK');
    throw err;
  } finally {
    client.release(); // forgetting this leaks the connection
  }
}
```

A forgotten `release()` is the classic cause of an app that works for a while and then hangs: every checked-out client is gone for good, the pool is empty, and new requests wait on `connectionTimeoutMillis`.

### Size the pool honestly

Total connections is `pool max × number of app processes`. Ten connections in a pool is fine; ten connections across 20 serverless function instances is 200, which is more than the default limit. A bigger pool is not faster either: past a small number, extra connections just compete for the same CPU and disk on the database. Start small and measure.

## Level 2: Why an App Pool Is Not Enough

An in-process pool only helps one process. It breaks down when:

- **You have many processes.** Clustered Node, many containers, or several services share one database, and each has its own pool.
- **You run serverless or short-lived functions.** Each instance may open its own connection, and freezing or scaling can leave many idle ones behind.
- **Next.js dev mode or hot reload** re-evaluates modules and creates a new pool each time unless you cache it on `globalThis`.

An external pooler sits between all your clients and Postgres. Clients connect to the pooler as if it were the database; the pooler multiplexes them onto a small number of real server connections. The standard tool is [PgBouncer](https://www.pgbouncer.org).

## PgBouncer in Docker Compose

Here is a minimal setup using the community `edoburu/pgbouncer` image, which builds its config from environment variables. Check the image's documentation for the variable names for the version you pull, since they are defined by the image, not by PgBouncer itself.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data

  pgbouncer:
    image: edoburu/pgbouncer
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_USER: postgres
      DB_PASSWORD: example
      POOL_MODE: transaction
      MAX_CLIENT_CONN: 500
      DEFAULT_POOL_SIZE: 20
      AUTH_TYPE: scram-sha-256
    ports:
      - "6432:5432"

volumes:
  pgdata:
```

Your app then connects to port 6432 instead of the database directly:

```
DATABASE_URL=postgres://postgres:example@localhost:6432/app
```

Up to 500 clients can connect, but PgBouncer keeps at most 20 server connections per database/user pair and hands them out as needed.

## Pool Modes: The Part That Bites

PgBouncer's `pool_mode` decides when a server connection goes back to the pool:

| Mode | Connection returned | Notes |
| --- | --- | --- |
| `session` | When the client disconnects | Safest, least multiplexing |
| `transaction` | When the transaction ends | Best sharing; the usual choice for apps |
| `statement` | After every statement | Multi-statement transactions are not allowed |

In transaction mode, two consecutive transactions from one client may run on different server connections. Anything that relies on **session state** can therefore misbehave:

- `SET` (without `SET LOCAL`), session-level advisory locks, `LISTEN`/`NOTIFY`, and `WITH HOLD` cursors do not work reliably.
- **Prepared statements** were historically the biggest problem. Support for protocol-level prepared statements in transaction mode was added in PgBouncer 1.21 (via `max_prepared_statements`), so check your version. On older versions, disable named prepared statements in your driver. Some drivers also prepare queries implicitly: for example, the `postgres` npm package has a `prepare: false` option for this.

If you need `LISTEN`/`NOTIFY`, give that one component a direct connection to Postgres and send everything else through the pooler.

## Do You Even Need It?

A rough guide:

- One or two app processes, a modest pool: `pg.Pool` alone is enough.
- Many instances, serverless, or several services on one database: add PgBouncer, or the pooler your managed provider offers (many hosted Postgres services ship one).
- Use `SELECT count(*) FROM pg_stat_activity;` to see how many connections you actually have before deciding.

## Checking the Pool Is Working

Two quick checks:

```sql
-- how many backends and what they are doing
SELECT state, count(*) FROM pg_stat_activity GROUP BY state;

-- the server limit
SHOW max_connections;
```

PgBouncer has its own admin console: connect to the special `pgbouncer` database and run `SHOW POOLS;` to see active, waiting, and idle counts. A non-zero `cl_waiting` means clients are queueing for a server connection, which tells you the pool is too small or queries are too slow.

## Takeaways

- One `Pool` per process, created at module scope, with a sensible `max`.
- Use `pool.query()` for single statements; `pool.connect()` plus `release()` in `finally` for transactions.
- Total connections is pool size times process count, so count across everything.
- Put PgBouncer in front when many clients share a database, and prefer transaction mode while avoiding session state.

For the basics of querying from Node, see [PostgreSQL for Node.js Developers](/posts/postgres), and for a full API using `pg`, see [Building a REST API with Node.js, Express, and PostgreSQL](/posts/rest-api-express-postgres).
