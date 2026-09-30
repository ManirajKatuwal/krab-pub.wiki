# Client Hydration (`krab_client`)

> **Canonical version:** [docs/architecture/hydration.md](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/architecture/hydration.md) — if this page and the doc ever differ, the doc is authoritative.

## Purpose

[`krab_client`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs) hydrates server-rendered islands in the browser via WASM.

*New in 0.6.0:* `lib.rs` is split into internal modules —
[`hydration.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs) (entry points),
[`reconcile.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/reconcile.rs),
[`resources.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/resources.rs) and
[`isolation.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/isolation.rs), beside
[`router.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/router.rs). No public API change from the split.

## The `web` feature decides whether any of this exists

**Read this before anything else on the page.** `web` gates the entire hydration
runtime — `hydrate()`, the reconciler, the client router's browser half. A build
without it is not a smaller runtime; it is a `hydrate()` that logs one line and
returns: ~15 KB instead of ~198 KB in 0.5.0 (~165 KB without the demo islands —
*new in 0.6.0*).

`web` was opt-in with no default for the whole 0.1–0.2 line, and no documented
build path asked for it. Everything published to crates.io before 0.4.0 was
therefore an inert stub: consumers installed the crate, called `hydrate()`, and
their islands never came alive. In 0.4.0 and 0.5.0 the defaults are
`["web", "demo-islands"]`, so the obvious command produces the working artifact.
**If you are on `krab_client` 0.2.0, upgrade.**

To check an artifact you did not build: the runtime contains the string
`data-krab-boundary-state` and a stub does not.

```sh
grep -a "data-krab-boundary-state" dist/pkg/<bundle>_bg.wasm
```

(Earlier docs and the `wasm-size` gate grepped for `Hydrating island`, a log
line compiled only under the `debug` feature, so the check failed on every
correct release build.)

### Islands live in your crate, not in `krab_client`

*New in 0.6.0:* the `demo-islands` feature and the
`krab_client::components` module (`Counter`, `Toggle`, `Likes`) are removed, and
the defaults are just `["web"]`. Every `#[island]` registers under its plain
name, so shipping islands from the framework claimed those three names in every
consumer's hydration registry.

`krab_client`'s own bundle therefore hydrates nothing. A bundle that hydrates
anything is built from **the crate that defines the islands**, for `wasm32`,
with that crate's own `web` feature on — `#[island]` selects its halves on
`feature = "web"` of the crate where it is written. The server links the same
crate *without* `web` to get the SSR wrapper markup (`data-island`,
`data-props`); with `web` on, an island renders bare markup and there is nothing
to hydrate. [`services/service_frontend_islands`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend_islands/Cargo.toml)
is the worked example: `service_frontend` depends on it without `web`, and
`wasm-pack build services/service_frontend_islands ... -- --features web`
produces `/pkg/service_frontend_islands.js`.

In 0.5.0, a server-side renderer depends on `krab_client` itself with
`default-features = false`. A workspace-wide `cargo build --workspace` still
unifies `web` on, because `krab_client` is itself a member and gets its own
defaults; package-scoped builds honour the opt-out.

The other feature is `debug` (verbose console tracing of the hydration walk).

## Hydration execution flow

1. Entry point: [`hydrate()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs)
2. Discover islands via `data-island` attributes.
3. Resolve island factory from inventory.
4. Build virtual node and reconcile with existing DOM via [`hydrate_recursive()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs)

`hydrate()` is idempotent — calling it twice does not double-bind listeners or
re-run effects on already-hydrated islands.

*New in 0.6.0:*

- A **reactive attribute** (a closure-valued attribute in `view!`,
  [ADR 0015](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0015-reactive-attributes.md))
  is bound to the adopted element with an effect. Its first run writes only
  where the DOM disagrees, and it never writes a form control's live
  `value`/`checked`/`selected` during adoption, which may hold input made before
  the bundle loaded.
- `<script>` and `<style>` elements are adopted without reconciling their text
  (the server emits it raw, with breakout sequences rewritten).
- `<Suspense>` markers are `Node::Comment` vnodes: the walk adopts the DOM
  comment in the marker's slot without comparing its text. After hydration the
  boundary is an ordinary dynamic region that swaps the fallback for its
  children when the last pending resource produces a value.

## Entry points

`hydrate()` walks the whole document. For markup that appears after first paint —
a modal, a lazily fetched panel — narrower entry points exist:

| Call | Scope | Use it when |
|---|---|---|
| `hydrate()` | every `[data-island]` in the document | Page load |
| `hydrate_within(root)` | `root` if it is an island, and every `[data-island]` inside it | Markup arrived after first paint |
| `hydrate_within_selector(selector)` | every document match of `selector`, and the islands inside each | Staged hydration: critical islands now, the rest on idle. Returns how many boundaries failed (*new in 0.6.0*) |
| `hydrate_island(element)` | `element` only | Driving hydration one island at a time. Returns the terminal boundary state, or `undefined` for a non-island (*new in 0.6.0*) |
| `unmount(root)` | `root`'s subtree | That markup is being removed. Detaches the listeners, dynamic regions, and effects that hydration created |

*New in 0.6.0:* every entry point is exported to
JavaScript under the same name — `hydrate_within` and `unmount` were Rust-only
in 0.5.0 — and every one is panic-isolated per island. Staged hydration becomes
a matter of calling the runtime in stages rather than hiding islands from it:

```js
import init, { hydrate_within_selector, start_router } from '/pkg/app.js';

await init();
hydrate_within_selector('[data-island]:not([data-island="Comments"])');
requestIdleCallback(() => hydrate_within_selector('[data-island="Comments"]'));
start_router();
```

Without `unmount()`, content removed from the DOM leaves its effects live for the
page's remaining lifetime. Pair them.

## Panic isolation

*New in 0.6.0.* `wasm32-unknown-unknown` is
`panic = "abort"`: a panic runs the hook and then traps, and `catch_unwind` never
returns `Err`. In 0.5.0 the trap escaped the whole hydration loop, so every
island after a panicking one stayed at `ssr` — unhydrated and silent.

Each island is now hydrated through a small JavaScript trampoline shipped inside
the bundle (a wasm-bindgen `inline_js` snippet under `pkg/snippets/`) that calls
back into wasm inside `try`/`catch`. A panicking island is stamped
`data-krab-boundary-state="error"`, gets a `role="alert"` fallback and an
`island_panic` diagnostic carrying the panic message, and hydration continues
with the next island. It needs no `unsafe-eval` in a Content-Security-Policy.

- **Serve `snippets/`.** The snippet must be served beside the glue `.js` file
  (serve the whole `pkg/` directory); a bundle served without it fails to load.
- **Best-effort recovery.** The frames that panicked are abandoned without
  running destructors: their allocations leak and a `RefCell` they held stays
  borrowed. The reactive runtime's per-thread position — current owner, current
  subscriber, `batch` and flush depths — is snapshotted before each island and
  restored after a trap, so the next island does not inherit the dead island's
  contexts and an abandoned `batch` does not freeze signal delivery. If that
  state cannot be restored, a `reactive_state_unrecoverable` diagnostic says so.
  A panic in the failed island's cleanup is logged as `island_cleanup_panic`.
- A `panic = "unwind"` build does not need the trampoline, and wasm-bindgen's
  `--force-enable-abort-handler` defeats it.

## Streaming

*New in 0.6.0.* Under progressive streaming SSR
([ADR 0017](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0017-progressive-streaming-ssr.md))
resolved `<Suspense>` content arrives later in the same response. The swap
script (`/_krab/stream.js`) moves it into place and dispatches
`krab:suspense-resolved` on `document`; `hydrate()` installs a listener that
calls `hydrate_within` on each swapped-in element, so streamed-in islands
hydrate whether they arrive before or after the bundle loads. A deferred
boundary belongs in page markup, not inside an island.

## Client-side routing

`start_router()` intercepts same-origin link clicks and Back/Forward, replaces
the contents of the element marked `data-krab-router-outlet`, and re-hydrates —
instead of reloading the document and discarding hydrated island state, scroll
position, and the warm WASM module. Start it *after* the first hydration pass.

Left to the browser: modified and non-primary clicks, `target`, `download`,
cross-origin URLs, and an explicit `data-krab-router-ignore`. Every failure — no
outlet on either page, a failed fetch — falls back to a full navigation.

*New in 0.6.0:* in-page `#fragment` links and
navigations to `/page#section` scroll to the element named by the fragment (by
`id`, then anchor `name`, trying the raw and percent-decoded forms); `#` and
`#top` scroll to the top. In 0.5.0 the router intercepted fragment links without
scrolling and always landed at the top.

Navigations send an `x-krab-router: 1` request header, so a server can tell an
in-app navigation from a document request and serve a lighter shell if it wants.

The router's logic shipped in 0.2.0 but was unreachable: it sat behind a feature
no documented build enabled. It became reachable in 0.4.0.

Reconciliation model:

- returns consumed node counts (`u32`) to keep parent-child alignment during traversal.
- applies mismatch strategy: replace/append with warnings rather than panic.
- *new in 0.6.0*: a dynamic region whose anchor comment
  failed to insert is detected and logged, instead of being treated as anchored.

## Resilience controls

- Boundary panic capture: [`catch_unwind(AssertUnwindSafe(..))`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs) on native targets; on `wasm32`, the JS trampoline in [`isolation.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/isolation.rs) (*new in 0.6.0*)
- Structured diagnostics helper: [`log_hydration_diagnostic()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs)
- Fallible DOM construction: [`create_dom_node()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/reconcile.rs) returns `Option<WebNode>`
- Graceful fallback rendering for failed islands.

Failure handling policy:

- unknown/malformed islands are skipped or boundary-marked.
- DOM op failures log diagnostics and continue where possible.
- fallback alert content prevents silent dead UI.

## Observability hooks

- `data-krab-boundary`
- `data-krab-boundary-state` (`ssr|hydrating|ok|patched|decode-error|error|missing-definition`)
- Console diagnostics on mismatch/fallback paths, including `island_panic`,
  `island_cleanup_panic` and `reactive_state_unrecoverable`
  (*new in 0.6.0*)

## Extension guidance

When changing hydration internals:

1. keep all browser API calls fallible.
2. preserve boundary-level isolation (avoid global hydration abort).
3. keep diagnostics structured and stable for triage.
4. re-run targeted wasm/client checks.
