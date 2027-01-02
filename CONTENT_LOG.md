# Content Log

| Date | Type | Summary |
|------|------|---------|
| 2026-05-30 | chore(seo) | Add dynamic sitemap.xml page and robots.txt |
| 2026-05-30 | chore(seo) | Add per-post OpenGraph and Twitter Card meta tags to post detail page |
| 2026-05-31 | docs | Replace generic create-next-app README with real project documentation |
| 2026-05-31 | post | New post "Self-Hosting a Homelab with Docker Compose" — declarative Compose patterns, healthchecks, named volumes, and self-running pg_dump backups. |
| 2026-05-31 | post | New post "Automating My Homelab with n8n" — self-hosted n8n in Docker, a webhook→Code node→notify workflow with accurate Code node API, and why it beats cron scripts. |
| 2026-05-31 | chore | bump Node engines to 22.x to unblock Vercel deploys |
| 2026-06-01 | post | New post "TypeScript in React: Practical Typing Patterns That Actually Help" — typed props, useState generics, event handler types, API responses, and generic custom hooks. |
| 2026-06-02 | chore(seo) | Add RSS 2.0 feed at /feed.xml with XML escaping, RFC 822 dates, atom:link self-ref, auto-discovery <link> in _app.js, and robots.txt reference. |
| 2026-06-03 | post | New post "Next.js App Router: What Changed and Why It Matters" — RSC default, file conventions, layouts, use client directive, Route Handlers vs API routes. |
| 2026-06-04 | chore(seo) | Fix duplicate viewport meta, replace fragile third-party OG image with self-hosted URL, fix apostrophe typo, improve home page title/description and canonical link, remove stale og:publish_date and unused Hero import. |
| 2026-06-05 | post | New post "Self-Hosting RustDesk: A Private Remote Desktop Server in Under 10 Minutes" — hbbs/hbbr Docker Compose setup, port table, public key extraction, ufw/firewalld rules, client config, and security notes. |
| 2026-06-06 | refactor(post) | Expand thin "Postgres Notes" stub into full "PostgreSQL for Node.js Developers" guide — Docker quickstart, CREATE/INSERT/SELECT/JOIN patterns, indexes, partial indexes, EXPLAIN ANALYZE, transactions, postgres npm package with parameterized queries, and sql.begin() transactions. |
| 2026-06-07 | refactor(post) | Expand stub "Mastering JavaScript" (23 lines, syntax error) into practical modern-JS reference — scoping, arrow functions, destructuring, template literals, map/filter/reduce, spread/rest, async/await with Promise.all, optional chaining, nullish coalescing, and ES modules. |
| 2026-06-08 | post | New post "Running Home Assistant in Docker: From Zero to Your First Automation" — Container mode Compose setup, host networking for mDNS, config layout, two real automations (presence-based lights, open-door alert with debounce), and keeping config in Git. |
| 2026-06-09 | chore(seo) | Add JSON-LD structured data (Schema.org BlogPosting on post pages, WebSite on home page) to improve Google rich-result eligibility and author attribution. |
| 2026-06-10 | post | New post "TanStack Query v5: Stop Managing Server State by Hand" — useQuery, useMutation, query invalidation, staleTime/gcTime/enabled config, and DevTools. |
| 2026-06-11 | feat(ux) | Add reading-time estimate (word count ÷ 200 wpm) to post cards and post header |
| 2026-06-12 | post | New post "useCallback and useMemo: When They Actually Help" — referential equality, stabilizing fn refs for useEffect deps and React.memo children, memoizing expensive computations, and when NOT to bother. |
| 2026-06-12 | fix(images) | Backfill 7 relevant AI cover illustrations (gpt-image-1) replacing gradient/missing covers; add scripts/gen-cover.mjs so future posts get real covers. |
| 2026-06-12 | post | New post "Docker Multi-Stage Builds: Smaller Images, Faster Deploys" — builder/runner pattern, Alpine bases, Next.js standalone output, layer caching tricks, and build-arg secret hygiene. |
| 2026-06-21 | refactor(post) | Expand thin "Bootstrap Framework" stub (34 lines, alpha install, typo) into full Bootstrap 5 React guide — grid, breakpoints table, utility classes, components, icons; fix broken inline image in react-helmet post (Flutter-main.png → react-helmet-main.png). |
| 2026-09-14 | post | New post "Zod: Stop Trusting Your API Responses at Runtime" — runtime schema validation, type inference with z.infer, API response parsing, env var validation, and Zod + React Hook Form. |
| 2026-09-22 | post | New TIL post "Object.groupBy() — JavaScript Finally Has a Native Group By" — ES2024 Object.groupBy and Map.groupBy, null-prototype result, React grouped-list example, and browser/Node support. |
| 2026-06-15 | post | New post "Building a REST API with Node.js, Express, and PostgreSQL" |
| 2026-06-20 | chore(perf) | Compress 17 oversized PNG images, saving about 7 MB |
| 2026-06-22 | post | New post "Kotlin + Jetpack Compose: Build Your First Android Screen Without XML" |
| 2026-06-27 | refactor(post) | Expand "MUI v5+: Styling with the sx Prop, styled(), and Custom Themes" |
| 2026-09-01 | post | New post "TIL: docker compose watch Syncs Code Without Restarting Containers" |
| 2026-09-10 | post | New post "TIL: Use React's key Prop to Reset Component State" |
| 2026-09-17 | post | New post "TIL: useDeferredValue — React's Built-in Way to Defer Expensive Renders" |
| 2026-09-23 | post | New post "Kotlin Coroutines: Async Android Without Callback Hell" |
| 2026-09-30 | post | New post "React Context + useReducer: Lightweight State Management Without Redux" |
| 2026-10-01 | chore(seo) | Add canonical, Open Graph and Twitter tags to /posts and /contact |
| 2026-10-10 | refactor(post) | Expand "Flutter Introduction" |
| 2026-10-12 | post | New post "Prisma ORM: Type-Safe Database Queries for Node.js" |
| 2026-10-14 | post | New post "Testing React with Vitest and React Testing Library" |
| 2026-10-15 | post | New post "TIL: TypeScript's satisfies Operator" |
| 2026-10-16 | post | New post "Zustand: Simple Global State Without the Boilerplate" |
| 2026-10-18 | refactor(post) | Expand "Webpack 5 and Module Bundling: A Practical Guide" |
| 2026-10-19 | post | New post "Next.js Server Actions: Forms Without the API Boilerplate" |
| 2026-10-21 | post | New post "Building a Type-Safe REST API with Express and TypeScript" |
| 2026-10-22 | post | New post "TIL: Promise.withResolvers() — A Cleaner Deferred Pattern" |
| 2026-10-23 | post | New post "React 19: The New APIs Worth Using Right Now" |
| 2026-10-24 | refactor(post) | Expand "SEO in React: Dynamic Meta Tags with react-helmet-async" |
| 2026-10-26 | post | New post "useReducer: Managing Complex State in React" |
| 2026-10-27 | post | New post "TIL: structuredClone() — JavaScript Has a Native Deep Clone" |
| 2026-10-28 | post | New post "GitHub Actions CI/CD for Your Next.js App" |
| 2026-10-29 | post | New post "TIL: toSorted(), toReversed(), toSpliced(), with() — Mutate-Free Array Methods" |
| 2026-10-30 | post | New post "Core Web Vitals in Next.js: Measuring and Fixing What Actually Matters" |
| 2026-11-01 | refactor(post) | Expand "REST APIs: A Practical Guide for Web Developers" |
| 2026-11-02 | post | New post "TypeScript Utility Types: The Ones You Will Actually Use" |
| 2026-11-03 | feat(ux) | Add an on-brand custom 404 page |
| 2026-11-04 | post | New post "Custom React Hooks: Extract, Reuse, and Actually Test Them" |
| 2026-11-04 | fix(images) | Replace covers on three older posts that shared an image with another post |
| 2026-11-04 | feat(covers) | Generate covers on local ComfyUI GPUs via scripts/cover_job.py; remove the OpenAI script |
| 2026-11-05 | post | New TIL post "findLast() and findLastIndex() — Search Arrays From the End" — ES2023 reverse-search array methods, type-guard overload, support table |
| 2026-11-06 | post | New post "React Suspense and Error Boundaries: Declarative Loading and Error States" — React.lazy + Suspense for code splitting, useSuspenseQuery from TanStack Query, class-based ErrorBoundary, react-error-boundary package, granular boundary placement. |
| 2026-11-07 | refactor(post) | Expand "Helper Files and Utility Functions in React" stub — TypeScript helpers, API/DB util patterns, file organization, MDN link; fix broken MUI v4 link in firebase-auth post |
| 2026-11-08 | refactor(post) | Expand thin "NextJS: Core Feature Overview" stub — add prose, working code examples for file-based routing, SSG, ISR, SSR, API routes, and a strategy-selection table |
| 2026-11-09 | post | New post "Next.js Middleware: Auth Guards, Redirects, and Edge Logic" — matcher config, JWT auth gating with jose, locale redirects, rewrite vs redirect, header forwarding, and Edge runtime constraints.
| 2026-11-10 | post | New TIL post "AbortSignal.timeout() — Add Fetch Timeouts in One Line" — replaces AbortController + setTimeout boilerplate, error handling for TimeoutError, AbortSignal.any() for combined signals, support table |
| 2026-11-11 | post | New post "Tailwind CSS in React: Utility-First Styling That Actually Scales" — installation, spacing scale, responsive breakpoint prefixes, dark mode, clsx/cn() helpers, and when NOT to use @apply |
| 2026-11-12 | post | New TIL post "TIL: `using` — TypeScript Built-in Resource Cleanup" — using/await using declarations, Symbol.dispose, AsyncDisposable, DisposableStack, tsconfig setup, support table |
| 2026-11-13 | post | New post "tRPC: End-to-End Type Safety Without a Schema" — procedures, Zod input validation, React hooks integration, RSC server caller, and auth context.
| 2026-11-14 | refactor(post) | Expand thin "React Overview" stub — rewrite with proper prose, working code examples for hooks (useEffect, useRef, useContext), lists+keys, event handling, React Router v6, Zustand, and correct all typos |
| 2026-11-15 | refactor(post) | Rewrite "React-Markdown" post — replace verbatim README copy with practical tutorial covering basic usage, remark-gfm, syntax highlighting with react-syntax-highlighter, custom components, raw HTML, and security |
| 2026-11-16 | post | New post "Drizzle ORM: SQL-First Type Safety for TypeScript" — schema-as-TypeScript, drizzle-kit migrations, CRUD query builder, relational queries with eager loading, and Drizzle vs Prisma comparison |
| 2026-11-17 | feat(ux) | Add copy-to-clipboard button to code blocks; move lang label to top-left for clean layout |
| 2026-11-18 | post | New post "TypeScript Generics: Write Functions That Work on Any Type" — type parameters, extends constraints, generic interfaces, type-safe fetch wrapper, and generic React components |
| 2026-11-19 | post | New TIL post "TIL: Set Now Has union(), intersection(), and difference()" — ES2024 native Set methods, support table, real-world pattern |
| 2026-11-20 | post | New post "TypeScript Template Literal Types: Type-Safe String Patterns" — basic syntax, union distribution, Capitalize/Uppercase intrinsic types, key remapping, infer extraction, typed event bus pattern |
| 2026-11-21 | chore(perf) | Compress 2 oversized PNG images (nextjs-file-based-routing.png 764KB→92KB, mastering-js-thumb.png 260KB→192KB), saving ~740KB |
| 2026-11-22 | fix(post) | Fix 5 code/prose bugs in featured "Firebase Auth Walkthrough" post: broken Alert.js return placement, mesage typo in setDoc catch, console.Console→console.log, createuserWithEmailAndPassword casing, Swith→Switch; improve excerpt |
| 2026-11-23 | post | New post "Vite: A Dev Server That Does Not Keep You Waiting" — ESM-based dev server, path aliases, env vars, migration from CRA, and production build
| 2026-11-24 | post | New TIL post "Promise.try() — Start Any Function in a Promise Chain" — ES2025 static method that wraps sync and async functions in a promise chain, polyfill, support table |
| 2026-11-25 | post | New post "useTransition and startTransition: Keep React Responsive During Expensive Updates" — transition concept, useTransition hook with isPending, standalone startTransition, Suspense integration, comparison with useDeferredValue
| 2026-11-26 | post | New TIL post "crypto.randomUUID() — Generate UUIDs Without a Package" — native UUID v4 generation in browsers and Node.js 14.17+, comparison with the uuid package, support table, drop-in replacement example
| 2026-11-27 | post | New post "Nginx as a Reverse Proxy with Docker: Route All Your Services Through One Port" — Docker Compose + nginx setup, subdomain routing, Let's Encrypt certbot bootstrap, WebSocket headers, rate limiting, and config test workflow |
| 2026-11-28 | refactor(post) | Expand TanStack Query v5 post — fix first-person opening, add optimistic updates, dependent queries, useInfiniteQuery, and prefetching sections |
| 2026-11-29 | chore(perf) | Convert flutter-intro inline image from PNG to JPEG (1200px wide, q82), saving ~580KB (692KB → 112KB) |
| 2026-11-30 | post | New post "React Native with Expo: Build Mobile Apps With Your React Skills" — core components, StyleSheet, Expo Router navigation, platform code, and EAS Build workflow |
| 2026-12-01 | post | New TIL post "URL.canParse() — Validate URLs Without try/catch" — static method returns true/false without throwing, with/without base URL, form validation and array-filter patterns, support table |
| 2026-12-02 | post | New post "Bun: One Tool for Running, Testing, and Bundling JavaScript" — runtime, package manager, test runner, Bun.serve() HTTP server, Bun.file() I/O, Node.js compatibility, and when to use Bun vs Node |
| 2026-12-03 | post | New TIL post "Error.cause — Chain Errors Without Losing Context" — ES2022 cause option on Error constructor, Node.js output format, TypeScript type narrowing, recursive root-cause walker, support table |
| 2026-12-04 | post | New post "WebSockets with Node.js and React: Real-Time Without Polling" — WebSocket protocol overview, Node.js ws server with broadcasting, React useWebSocket hook, Nginx proxy config, and when to use WebSockets vs SSE
| 2026-12-05 | chore(perf) | Convert 2 PNG covers to JPEG (mastering-js-thumb 195KB→28KB, react-markdown 123KB→88KB) and remove unused orphaned nextjs-app-router.png (136KB); total saving ~454KB
| 2026-12-06 | chore(perf) | Remove 2 orphaned site images (max.png 2.7MB + myimage.png 117KB); convert getting-started-nextjs cover PNG→JPEG (133KB→36KB); total saving ~2.9MB |
| 2026-12-07 | post | New post "Hono: A Web Framework That Runs Anywhere You Deploy" — Fetch API-based routing, Node.js/Bun adapters, middleware, Zod validation, route grouping, and comparison with Express |
| 2026-12-08 | post | New TIL post "Iterator Helpers — Lazy map, filter, and take on Any Iterator" — ES2025 Iterator.prototype methods (map, filter, take, drop, flatMap, toArray, etc.), lazy chaining, generator use case, Iterator.from(), support table |
| 2026-12-09 | post | New post "TypeScript Decorators: Annotate Classes and Methods Without Repeating Yourself" — standard TC39 decorators in TS 5.0+, method/class/accessor/field decorators, logging, registry, clamp, memoize, addInitializer patterns |
| 2026-12-10 | post | New TIL post "Array.fromAsync() — Collect an Async Iterable Into an Array" — async sibling of Array.from(), async generator drain, async mapFn, sync iterable of promises, support table |
| 2026-12-11 | post | New post "Coolify: Self-Host Your Deployments and Skip the Platform Tax" — install on a VPS, deploy a Next.js app with Nixpacks, Postgres database, persistent volumes, preview deployments, and one-click service templates |
| 2026-12-12 | refactor(post) | Expand featured "Self-Hosting a Homelab with Docker Compose" post — add Compose profiles section (selective service starting with --profile) and include: section (splitting large stacks across multiple files, Compose v2.20+) |
| 2026-12-13 | refactor(post) | Expand n8n post — add Schedule Trigger section with cron examples and $now Luxon usage, add Further Reading links to Compose/Nginx/Home Assistant posts |
| 2026-12-14 | post | New post "Redis with Node.js: Caching, Rate Limiting, and Pub/Sub" — Docker Redis setup, ioredis connection, cache get/set with TTL, cache invalidation, INCR-based rate limiting, and Pub/Sub with separate connections |
| 2026-12-15 | post | New TIL post "BroadcastChannel — Sync State Across Browser Tabs Without a Server" — native cross-tab messaging API, sign-out-everywhere pattern, localStorage events comparison, support table, cleanup |
| 2026-12-16 | post | New post "TypeScript Conditional Types: Write Types That Adapt to Their Input" — basic syntax, distributive behaviour, infer keyword, built-in utilities, union filtering with never, FunctionKeys pattern |
| 2026-12-17 | post | New TIL post "Object.hasOwn() — The Safe Way to Check Own Properties" — ES2022 static method replacing hasOwnProperty.call(), prototype-less objects edge case, shadowing edge case, TypeScript lib.es2022 usage |
| 2026-12-18 | post | New post "PostgreSQL Full-Text Search: Build Real Search Without Elasticsearch" — tsvector/tsquery, websearch_to_tsquery, generated column + GIN index, ts_rank weights, ts_headline, Node.js pg search endpoint, prefix matching, and limits |
| 2026-12-19 | docs | Refresh README project structure — add Spotlight/BeltChip/Footer components, lib/belts.js and site.js, feed.xml, latest-posts API, scripts/cover_job.py, images/site |
| 2026-12-20 | refactor(post) | Add Further Reading cross-links to conditional-types, template-literal-types, and postgres-full-text-search posts (previously had no internal links); verified all existing internal /posts/ links resolve |
| 2026-12-21 | post | New post "Room Database for Android: Local Persistence with Kotlin, Flow, and KSP" — entities, DAOs, Flow queries, ViewModel/Compose wiring, relations, migrations, type converters, and DAO tests |
| 2026-12-22 | post | New TIL post "Intl.RelativeTimeFormat — \"3 Days Ago\" Without moment.js" — relative time formatting, numeric auto, locales, style, unit-picker helper, React/hydration note |
| 2026-12-23 | post | New post "Server-Sent Events: One-Way Real-Time Streaming Over Plain HTTP" — SSE wire format, dependency-free Node server, EventSource, React hook, Last-Event-ID replay, proxy/HTTP2/auth gotchas |
| 2026-12-24 | post | New TIL post "Intl.ListFormat — \"A, B, and C\" Without Hand-Rolled Joins" — conjunction/disjunction/unit types, style option, locale differences, formatToParts in React, support table |
| 2026-12-25 | post | New post "Tailscale: Reach Your Homelab From Anywhere Without Opening Ports" — tailnet setup, MagicDNS, subnet routers, exit nodes, Docker sidecar, tailscale serve, ACL tags, gotchas |
| 2026-12-30 | post | New post "PostgreSQL Connection Pooling: node-postgres Pool and PgBouncer" — why connections run out, pg.Pool config, transactions with pool.connect, PgBouncer Compose setup, pool modes and prepared-statement caveats |
| 2026-12-31 | post | New TIL post "Array.prototype.at() — Negative Indexes Without arr[arr.length - 1]" — negative indexing, strings/typed arrays, UTF-16 caveat, integer coercion, TypeScript undefined return |
| 2027-01-01 | post | New post "next/image Deep Dive: Sizes, Remote Images, and Blur Placeholders" — on-demand optimizer, static imports, remotePatterns, sizes prop, fill, blur placeholders, priority, formats/cache config |
| 2027-01-02 | refactor(post) | Add Further Reading cross-links to home-assistant-on-docker, nginx-reverse-proxy-docker, self-hosting-homelab-docker-compose, docker-multi-stage-builds, drizzle-orm-typescript-postgres, and a reciprocal link from nextjs-core-web-vitals to nextjs-image-optimization; audited all posts for frontmatter, belts, images and internal links (no issues) |
