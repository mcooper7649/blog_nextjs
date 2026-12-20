---
title: 'PostgreSQL Full-Text Search: Build Real Search Without Elasticsearch'
date: '2026-12-18'
image: cover.jpg
excerpt: Use tsvector, tsquery, GIN indexes, and ranking to add fast, typo-tolerant-enough search to a Node.js app using only PostgreSQL.
isFeatured: false
belt: green
---

Most apps that need "a search box" reach for `LIKE '%term%'` first. It works until the table grows: a leading wildcard cannot use a normal B-tree index, so every query scans every row, and it knows nothing about language. Searching for "running" will not find "run", and results come back in no particular order.

PostgreSQL ships with a full-text search engine that fixes all of that. For many applications it is enough, and it means one less service to deploy. This post walks through the core pieces and a working Node.js setup.

## The Two Types: tsvector and tsquery

Full-text search revolves around two types.

- `tsvector` is a document, preprocessed into a sorted list of normalized words (called lexemes) with their positions.
- `tsquery` is a search expression, also normalized, that can be matched against a `tsvector` with the `@@` operator.

```sql
SELECT to_tsvector('english', 'The quick brown foxes were running');
-- 'brown':3 'fox':4 'quick':2 'run':6
```

Notice what happened: the stop words ("the", "were") were dropped, "foxes" became "fox", and "running" became "run". That is the `english` text search configuration at work. Now match a query against it:

```sql
SELECT to_tsvector('english', 'The quick brown foxes were running')
       @@ to_tsquery('english', 'run & fox');
-- true
```

The query `run & fox` is stemmed the same way as the document, so it matches even though neither word appears verbatim.

## Turning User Input Into a Query

`to_tsquery` expects strict syntax (`&`, `|`, `!`, `<->`) and throws an error on malformed input, which is a poor fit for a search box. Postgres offers friendlier parsers:

| Function | Input style | Behavior |
|----------|-------------|----------|
| `plainto_tsquery` | Plain words | ANDs all terms together |
| `phraseto_tsquery` | Plain words | Requires the words adjacent and in order |
| `websearch_to_tsquery` | Web-search syntax | Supports `"quoted phrases"`, `or`, and `-excluded` |

For user-facing search, `websearch_to_tsquery` is usually the right choice because it never raises a syntax error and understands the conventions people already know:

```sql
SELECT websearch_to_tsquery('english', '"docker compose" -swarm');
-- 'docker' <-> 'compos' & !'swarm'
```

## A Searchable Table

Here is a table of articles. Instead of computing the `tsvector` on every query, store it in a generated column so Postgres keeps it in sync automatically (generated columns require PostgreSQL 12 or newer):

```sql
CREATE TABLE articles (
  id         serial PRIMARY KEY,
  title      text NOT NULL,
  body       text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  search     tsvector GENERATED ALWAYS AS (
    setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
    setweight(to_tsvector('english', coalesce(body,  '')), 'B')
  ) STORED
);
```

`setweight` labels lexemes with a weight from `A` (most important) to `D`. Here a match in the title counts more than a match in the body, which feeds into ranking in a moment.

## Index It With GIN

Without an index, Postgres still has to compute matches row by row. A GIN (Generalized Inverted Index) maps each lexeme to the rows containing it, which is exactly what text search needs:

```sql
CREATE INDEX articles_search_idx ON articles USING GIN (search);
```

You can confirm the index is used with `EXPLAIN`:

```sql
EXPLAIN SELECT id FROM articles
WHERE search @@ websearch_to_tsquery('english', 'docker');
```

On a tiny table the planner may still choose a sequential scan, because that is genuinely cheaper for a few rows. Test with realistic data volumes before drawing conclusions.

## Ranking and Highlighting

Matching is only half the job; people expect the best result first. `ts_rank` scores a match using the weights you assigned, and `ts_headline` produces a snippet with matched terms wrapped in markup:

```sql
SELECT
  id,
  title,
  ts_rank(search, query) AS rank,
  ts_headline('english', body, query,
              'StartSel=<mark>, StopSel=</mark>, MaxFragments=2') AS snippet
FROM articles,
     websearch_to_tsquery('english', 'docker compose') AS query
WHERE search @@ query
ORDER BY rank DESC
LIMIT 10;
```

One caution: `ts_headline` re-parses the original text, so it is expensive. Apply it only to the final page of results (as the `LIMIT` does here), never to every matching row. Also, since it emits markup built from your data, treat the snippet as untrusted HTML if the body can contain user input, and sanitize before rendering it.

## Using It From Node.js

With the `pg` package, the user's string is passed as a parameter, so there is no SQL injection risk and no need to escape anything:

```js
import pg from 'pg';

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

export async function searchArticles(term, limit = 10) {
  const { rows } = await pool.query(
    `SELECT id, title,
            ts_rank(search, query) AS rank,
            ts_headline('english', body, query,
                        'StartSel=<mark>, StopSel=</mark>, MaxFragments=2') AS snippet
       FROM articles,
            websearch_to_tsquery('english', $1) AS query
      WHERE search @@ query
      ORDER BY rank DESC, created_at DESC
      LIMIT $2`,
    [term, limit]
  );
  return rows;
}
```

Wire it to an Express route and you have a working search endpoint:

```js
app.get('/api/search', async (req, res) => {
  const q = String(req.query.q ?? '').trim();
  if (!q) return res.json([]);
  res.json(await searchArticles(q));
});
```

## Prefix Matching for Search-As-You-Type

Stemming does not help with half-typed words: "doc" will not match "docker". `to_tsquery` supports a prefix marker `:*` for this. Since it needs strict syntax, build the query yourself from sanitized words:

```js
function toPrefixQuery(input) {
  return input
    .split(/\s+/)
    .map((w) => w.replace(/[^\p{L}\p{N}]/gu, ''))
    .filter(Boolean)
    .map((w) => `${w}:*`)
    .join(' & ');
}

// "dock comp" -> "dock:* & comp:*"
const { rows } = await pool.query(
  `SELECT id, title FROM articles
    WHERE search @@ to_tsquery('english', $1) LIMIT 8`,
  [toPrefixQuery(userInput)]
);
```

Stripping everything except letters and digits is what keeps `to_tsquery` from throwing on stray punctuation. Guard against an empty result from `toPrefixQuery` before running the query.

## Know the Limits

Postgres full-text search is lexical, not semantic and not fuzzy. Keep these in mind:

- **No typo tolerance.** "dokcer" will not match "docker". If you need that, add the `pg_trgm` extension, which supports similarity matching and can be combined with full-text search.
- **Language matters.** The configuration (`english` above) controls stemming and stop words. Pick the one matching your content, or use `simple` to disable stemming.
- **Relevance is basic.** `ts_rank` is serviceable, but it lacks the tuning options of a dedicated engine.
- **Very large or multi-tenant search workloads** may eventually justify a dedicated search service.

## When to Use It

If your data already lives in Postgres and you need keyword search over thousands to millions of rows, this approach is hard to beat on simplicity: no second datastore to sync, transactional consistency with your writes, and a handful of SQL features you already have. Start here, measure, and only add infrastructure when a real requirement outgrows it.


## Further Reading

- [PostgreSQL for Node.js Developers](/posts/postgres) — setup, queries, and connecting from Node
- [Building a REST API with Node.js, Express, and PostgreSQL](/posts/rest-api-express-postgres) — wire a search query into an endpoint
- [Drizzle ORM with TypeScript and Postgres](/posts/drizzle-orm-typescript-postgres) — typed queries, including raw SQL fragments
