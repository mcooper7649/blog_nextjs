---
title: 'TIL: BroadcastChannel — Sync State Across Browser Tabs Without a Server'
date: '2026-12-15'
image: cover.jpg
excerpt: The native BroadcastChannel API lets tabs on the same origin talk to each other directly — no WebSocket, no polling, no localStorage hack.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'A grid of identical glowing amber windows on a dark building, one window sends a bright beam of light to all the others, one beam painted vermilion.'
---

You have almost certainly needed this: a user signs out in one tab, but every other open tab stays logged in until they reload. The usual fix is a `storage` event listener on `localStorage`, but that only fires in *other* tabs, not the current one, and it carries the event's key/value as a string you have to parse.

`BroadcastChannel` is the cleaner native solution.

## The API

```js
// sender.js
const channel = new BroadcastChannel('auth');
channel.postMessage({ type: 'logout' });
```

```js
// receiver.js (any other tab on the same origin)
const channel = new BroadcastChannel('auth');
channel.onmessage = (event) => {
  console.log(event.data); // { type: 'logout' }
};
```

Tabs that create a channel with the same name are automatically connected. `.postMessage()` sends any structured-cloneable value — objects, arrays, `ArrayBuffer`, etc. — to every other tab that has the same channel open. The sending tab itself does **not** receive its own message.

## Practical example: sign out everywhere

```ts
const AUTH_CHANNEL = 'auth-sync';

export function broadcastLogout() {
  const ch = new BroadcastChannel(AUTH_CHANNEL);
  ch.postMessage({ type: 'logout' });
  ch.close(); // fire-and-forget; close immediately
}

export function listenForLogout(onLogout: () => void) {
  const ch = new BroadcastChannel(AUTH_CHANNEL);
  ch.onmessage = (e) => {
    if (e.data?.type === 'logout') onLogout();
  };
  return () => ch.close(); // return a cleanup function
}
```

In a React app you would call `listenForLogout` inside a `useEffect` and return the cleanup:

```ts
useEffect(() => {
  return listenForLogout(() => {
    clearAuthTokens();
    router.push('/login');
  });
}, []);
```

## When to prefer `localStorage` events

`storage` events are still useful when you need persistence across a full reload — if the message needs to survive a page refresh, write to `localStorage` and read it on mount. `BroadcastChannel` messages are ephemeral: a tab that opens *after* you call `.postMessage()` misses the event entirely.

## Browser and Node support

| Environment | Supported |
|---|---|
| Chrome | 54+ |
| Firefox | 38+ |
| Safari | 15.4+ |
| Edge | 79+ |
| Node.js | 15.4+ (via `worker_threads`) |

Coverage is excellent. You can use this today without a polyfill in any modern app.

## Cleanup

Always call `.close()` when you are done. Each `new BroadcastChannel()` registers a listener; neglecting to close them is a memory leak in long-lived SPAs.

---

Other cross-tab patterns worth knowing: `SharedWorker` for heavier coordination logic, `Service Worker` for offline-aware sync, and the [Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API) for mutex-style coordination between tabs.
