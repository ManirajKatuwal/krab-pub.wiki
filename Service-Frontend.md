# Service: Frontend (`service_frontend`)

## Role

[`service_frontend/src/main.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/main.rs) serves SSR pages, island hydration bootstrapping, API endpoints, and cache middleware.

## Responsibilities

- server-side page rendering, including progressive streaming (*new in 0.6.0*)
- static/data endpoint handling
- island hydration bootstrapping scripts
- cache management with explicit authority model

## Islands and the browser bundle

*New in 0.6.0:* the frontend's islands (`Counter`,
`Toggle`, `Likes`) live in a separate library crate,
[`services/service_frontend_islands`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend_islands/src/lib.rs),
which is also the browser bundle. `service_frontend` links it without `web` to
render the island wrappers; `wasm-pack` builds it with `web`:

```bash
wasm-pack build services/service_frontend_islands --release --target web --out-dir ../../dist/pkg -- --features web
```

The page loads `/pkg/service_frontend_islands.js` (asset-manifest key
`service_frontend_islands.js`; `krab.toml`'s `client_package` names the crate).
Serve all of `pkg/`, including `pkg/snippets/`. In 0.5.0 the islands ship
inside `krab_client` behind `demo-islands` and the page loads
`/pkg/krab_client.js`, which hydrates nothing against 0.6.0.

## Route and runtime surface

Operational routes:

- `/health`
- `/ready`
- `/metrics` — *new in 0.5.0*: authenticated unless `KRAB_METRICS_PUBLIC=true`
- `/metrics/prometheus` — same

Application routes include:

- SSR pages (home/about/greet/blog/...)
- data and API helper endpoints
- hydration bootstrapping script integration

*New in 0.6.0:*

- `/streaming` — progressive (out-of-order) streaming SSR demo
  ([ADR 0017](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0017-progressive-streaming-ssr.md)),
  implemented in [`streaming.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/streaming.rs).
  The shell flushes with `<Suspense>` fallbacks and each resolved boundary
  follows in the same response; `/_krab/stream.js` is the swap script.
- `/_krab/home.js` — the home page's hydration runtime (see
  [Content-Security-Policy](#content-security-policy)).
- `GET /api/users/{id}` and `POST /api/users`, authenticated, served through
  the users-contract adapter (in-process or remote REST, chosen by the
  topology). In 0.5.0 the adapter was built but only its `kind` was read, so the
  split-topology selection had no observable effect. In a distributed topology
  `GET /api/users/{id}` forwards the caller's `Authorization`, and upstream
  errors no longer echo internal URLs.
- The service declares its public routes in code
  (`RuntimeState::with_public_paths`: `/`, `/contact`, `/api/contact`,
  `/api/status`, `/data/dashboard`, `/rpc/version`, `/rpc/now`,
  `/asset-manifest.json`, `/blog/*`, `/pkg/*`, `/streaming`, `/_krab/stream.js`,
  `/_krab/home.js`) instead of relying on the framework's deprecated default
  open-path list. An explicit `KRAB_AUTH_OPEN_PATHS` overrides them completely.
- Every page has a shared nav outside a `data-krab-router-outlet`, and the
  client router starts after the first hydration pass.

## Hydration bootstrap

*New in 0.6.0:* the page stages hydration with
`krab_client`'s `hydrate_within_selector` — critical islands first, deferred
ones on idle — and failed islands report `KRAB-HYDRATE-510`. The hand-written
deferral JS of 0.5.0 (`classifyIslandsForDeferredHydration`,
`freezeCriticalIslandsAfterHydration`, `activateDeferredIslands`) and the
`data-island-deferred`, `data-island-hydrated` and `data-krab-priority`
attributes it wrote are gone.

The server puts the bundle's `sha256` digest on the `modulepreload`, so the
browser refuses a bundle whose bytes do not match, and the page compares the
manifest's digest with the one it was rendered with. In 0.5.0 the page only
checked that the manifest's integrity *began with* `sha256-`, and imported the
module unverified.

### Content-Security-Policy

*New in 0.6.0:* the home page runs under Krab's own CSP
(`script-src 'self' 'wasm-unsafe-eval'`). Its hydration runtime used to be an
inline module script, which that CSP blocks — so under the framework's security
headers the 0.5.0 home page never hydrated. The runtime is now served from
`/_krab/home.js` and configured by a `<script type="application/json">` data
block, and a test fails if any page carries an inline executable script. The
0.5.0 home page also never hydrated for a second reason: its module script went
through `view!` as escaped text, so `=>` reached the browser as `=&gt;`.

## Cache model

- `CacheAuthority::Isr` for selected page routes
- `CacheAuthority::Distributed` for selected API/static payload routes
- separation implemented in [`cache_authority()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/src/cache.rs)

Behavioral contract:

- ISR routes should not be served from distributed cache path.
- distributed cache routes should avoid ISR revalidation semantics.
- cache/debug headers should communicate path decisions (`x-cache`, `x-isr-state`).
- *new in 0.5.0*: ISR keys and revalidation carry the locale dimension,
  so one locale cannot poison another or be overwritten by an English
  revalidation. `@` and `%` are escaped in both the path and the locale, so a
  request path containing `@` cannot be read as a locale suffix. Entries cached
  under the old key format miss once after the upgrade.
- *new in 0.6.0*: the response cache buffers a body only
  up to `KRAB_CACHE_MAX_BODY_BYTES`; past it the response streams through
  uncached. It used to buffer the whole body and check the cap afterwards, which
  undid streaming on `/`.

## Operational notes

- exposes `/health`, `/ready`, and metrics endpoints
- CI smoke validates runtime availability
- *new in 0.5.0*: request-path `spawn_blocking` failures map to 500
  responses instead of panicking a worker thread

## Extension checklist

When adding/changing routes:

1. classify route cache authority explicitly.
2. add/adjust middleware tests for expected headers and freshness behavior.
3. confirm hydration scripts remain aligned with island registration contracts.
4. declare a public route in `FRONTEND_PUBLIC_PATHS` rather than relying on the default open-path list, and serve scripts as external files — never inline — so the page keeps running under the CSP (*new in 0.6.0*).

## Related references

- [Client Hydration](Client-Hydration)
- [CI/CD and Governance](CI-CD-and-Governance)
