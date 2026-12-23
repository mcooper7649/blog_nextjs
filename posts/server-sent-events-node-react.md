---
title: 'Server-Sent Events: One-Way Real-Time Streaming Over Plain HTTP'
date: '2026-12-23'
image: cover.jpg
excerpt: Server-Sent Events push updates from server to browser over a normal HTTP response, with automatic reconnection built in. Build an SSE endpoint in Node.js and consume it from React.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A single stone water channel carrying a steady stream of glowing paper lanterns in one direction toward a small wooden pavilion, with one lantern painted vermilion'
---

If your app only needs the server to push data to the browser — build progress, notifications, a live dashboard, streamed LLM output — a WebSocket is often more machinery than you need. **Server-Sent Events (SSE)** do one-way streaming over an ordinary HTTP response, and the browser handles reconnection for you.

## SSE vs WebSockets

| | SSE | WebSocket |
|---|---|---|
| Direction | Server → client | Bidirectional |
| Transport | Plain HTTP | Upgraded protocol |
| Reconnect | Built in | You write it |
| Data | UTF-8 text | Text or binary |
| Resume | `Last-Event-ID` header | You design it |

If the client mostly listens and occasionally sends a normal `fetch` POST, SSE is usually enough. See the [WebSockets post](/posts/websockets-node-react) for the bidirectional case.

## The Wire Format

An SSE response has `Content-Type: text/event-stream` and stays open. Each message is lines of text ending with a blank line:

```text
id: 42
event: progress
data: {"percent": 60}

```

- `data:` is the payload (multiple `data:` lines are joined with newlines).
- `event:` names the event. Without it, the browser fires a generic `message` event.
- `id:` sets the last event ID the browser will send back on reconnect.
- `retry:` suggests a reconnect delay in milliseconds.
- A line starting with `:` is a comment, handy as a keep-alive.

## A Node.js Server (No Dependencies)

```js
// server.js
import http from 'node:http';

const clients = new Set();
let nextId = 1;

function broadcast(event, data) {
  const id = nextId++;
  const message =
    `id: ${id}\nevent: ${event}\ndata: ${JSON.stringify(data)}\n\n`;
  for (const res of clients) res.write(message);
}

const server = http.createServer((req, res) => {
  if (req.url === '/events') {
    res.writeHead(200, {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      Connection: 'keep-alive',
      'Access-Control-Allow-Origin': 'http://localhost:5173',
    });
    res.write('retry: 3000\n\n');

    clients.add(res);
    req.on('close', () => clients.delete(res));
    return;
  }

  res.writeHead(404).end();
});

// Demo: emit a tick every 2 seconds
setInterval(() => broadcast('tick', { time: new Date().toISOString() }), 2000);

// Keep proxies from closing idle connections
setInterval(() => {
  for (const res of clients) res.write(': keep-alive\n\n');
}, 25000);

server.listen(3001, () => console.log('SSE on http://localhost:3001/events'));
```

Three things matter here: the `text/event-stream` content type, never calling `res.end()`, and removing the response from your set when the client disconnects (`req.on('close', ...)`), otherwise you leak connections and write to dead sockets.

Adjust the `Access-Control-Allow-Origin` value to wherever your frontend runs. If client and server share an origin, you do not need it at all.

## The Browser API: EventSource

```js
const source = new EventSource('http://localhost:3001/events');

source.addEventListener('tick', (e) => {
  const data = JSON.parse(e.data);
  console.log(data.time);
});

source.onerror = () => {
  // The browser retries automatically; this fires on each failure.
  console.log('connection lost, retrying...');
};

// later
source.close();
```

Named events (`event: tick`) need `addEventListener`; `onmessage` only receives events with no `event:` field. `EventSource` reconnects on its own and sends the `Last-Event-ID` header with the last `id` it saw, so your server can replay anything missed.

## A React Hook

```jsx
import { useEffect, useState } from 'react';

export function useEventStream(url, eventName) {
  const [data, setData] = useState(null);
  const [connected, setConnected] = useState(false);

  useEffect(() => {
    const source = new EventSource(url);

    source.onopen = () => setConnected(true);
    source.onerror = () => setConnected(false);

    const handler = (e) => setData(JSON.parse(e.data));
    source.addEventListener(eventName, handler);

    return () => {
      source.removeEventListener(eventName, handler);
      source.close();
    };
  }, [url, eventName]);

  return { data, connected };
}
```

```jsx
function Clock() {
  const { data, connected } = useEventStream('http://localhost:3001/events', 'tick');
  return (
    <p>
      {connected ? 'Live' : 'Reconnecting…'} — {data?.time ?? 'waiting'}
    </p>
  );
}
```

The cleanup function closes the connection when the component unmounts or the URL changes. In React Strict Mode's development double-mount, you will see the stream open, close, and open again — that is expected.

## Resuming After a Disconnect

Because the server sets `id:` on each message, the browser sends `Last-Event-ID` when it reconnects. Keep a small buffer of recent events and replay what the client missed:

```js
const history = []; // { id, message }

function broadcast(event, data) {
  const id = nextId++;
  const message = `id: ${id}\nevent: ${event}\ndata: ${JSON.stringify(data)}\n\n`;
  history.push({ id, message });
  if (history.length > 100) history.shift();
  for (const res of clients) res.write(message);
}

// in the /events handler, before clients.add(res):
const lastId = Number(req.headers['last-event-id']);
if (lastId) {
  for (const item of history) if (item.id > lastId) res.write(item.message);
}
```

For anything that must not be lost, back this with a durable store rather than memory.

## Gotchas

- **Proxy buffering.** Nginx buffers responses by default, which delays or breaks SSE. Either set `proxy_buffering off;` for the location, or send an `X-Accel-Buffering: no` header from your app. Also set `proxy_http_version 1.1;` and raise `proxy_read_timeout`. The [Nginx reverse proxy post](/posts/nginx-reverse-proxy-docker) covers the surrounding config.
- **HTTP/1.1 connection limits.** Browsers cap connections per domain (commonly six) over HTTP/1.1, and each open `EventSource` uses one. Over HTTP/2 the limit is far higher because streams are multiplexed, so serve over HTTP/2 in production.
- **No custom headers.** `EventSource` cannot set an `Authorization` header. Use cookies (with `withCredentials: true` for cross-origin), or a short-lived token in the query string, or read the stream with `fetch` instead.
- **GET only.** `EventSource` makes GET requests with no body. Streaming responses to a POST requires `fetch` and a `ReadableStream` reader.
- **Text only.** Send JSON and parse it; binary needs a different transport.

## When to Choose SSE

Pick SSE when the flow is server-to-client and you want simplicity: notifications, live metrics, job progress, activity feeds. Reach for WebSockets when clients send frequent messages too (chat, collaborative editing, games). Both are far better than polling an endpoint every few seconds.
