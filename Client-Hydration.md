# Client Hydration (`krab_client`)

## Purpose

[`krab_client`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs) hydrates server-rendered islands in the browser via WASM.

## The `web` feature decides whether any of this exists

**Read this before anything else on the page.** `web` gates the entire hydration
runtime — `hydrate()`, the reconciler, the client router's browser half. A build
without it is not a smaller runtime; it is a `hydrate()` that logs one line and
returns. ~15 KB instead of ~198 KB.

`web` was opt-in with no default for the whole 0.1–0.2 line, and no documented
build path asked for it. Everything published to crates.io before 0.4.0 was
therefore an inert stub: consumers installed the crate, called `hydrate()`, and
their islands never came alive. As of 0.4.0 the defaults are
`["web", "demo-islands"]`, so the obvious command produces the working artifact.
**If you are on `krab_client` 0.2.0, upgrade.**

A server-side renderer wants the *other* half of `#[island]` — the SSR wrapper
markup — and must opt out with `default-features = false`. With `web` on, an
island renders bare markup instead of the `data-island` wrapper the bundle later
looks for. [`service_frontend`](https://github.com/ManirajKatuwal/krab-pub/blob/main/services/service_frontend/Cargo.toml)
does this. Note that a workspace-wide `cargo build --workspace` still unifies
`web` on, because `krab_client` is itself a member and gets its own defaults;
package-scoped builds honour the opt-out.

The other features are `demo-islands` (the bundled `Counter`/`Toggle`/`Likes`,
deprecated and removed in 0.6.0) and `debug` (verbose console tracing of the
hydration walk).

## Hydration execution flow

1. Entry point: [`hydrate()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)
2. Discover islands via `data-island` attributes.
3. Resolve island factory from inventory.
4. Build virtual node and reconcile with existing DOM via [`hydrate_recursive()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)

`hydrate()` is idempotent — calling it twice does not double-bind listeners or
re-run effects on already-hydrated islands.

## Partial hydration and teardown

`hydrate()` walks the whole document. For markup that appears after first paint —
a modal, a lazily fetched panel — two narrower entry points exist:

- `hydrate_within(root)` walks one element rather than the document.
- `unmount(root)` detaches the listeners, dynamic regions, and effects that
  hydration created under `root`.

Without `unmount()`, content removed from the DOM leaves its effects live for the
page's remaining lifetime. Pair them.

## Client-side routing

`start_router()` intercepts same-origin link clicks and Back/Forward, replaces
the contents of the element marked `data-krab-router-outlet`, and re-hydrates —
instead of reloading the document and discarding hydrated island state, scroll
position, and the warm WASM module.

Left to the browser: modified and non-primary clicks, `target`, `download`,
cross-origin URLs, and an explicit `data-krab-router-ignore`. Every failure — no
outlet on either page, a failed fetch — falls back to a full navigation.

Navigations send an `x-krab-router: 1` request header, so a server can tell an
in-app navigation from a document request and serve a lighter shell if it wants.

The router's logic shipped in 0.2.0 but was unreachable: it sat behind a feature
no documented build enabled. It became reachable in 0.4.0.

Reconciliation model:

- returns consumed node counts (`u32`) to keep parent-child alignment during traversal.
- applies mismatch strategy: replace/append with warnings rather than panic.

## Resilience controls

- Boundary panic capture: [`catch_unwind(AssertUnwindSafe(..))`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)
- Structured diagnostics helper: [`log_hydration_diagnostic()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs)
- Fallible DOM construction: [`create_dom_node()`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/lib.rs) returns `Option<WebNode>`
- Graceful fallback rendering for failed islands.

Failure handling policy:

- unknown/malformed islands are skipped or boundary-marked.
- DOM op failures log diagnostics and continue where possible.
- fallback alert content prevents silent dead UI.

## Observability hooks

- `data-krab-boundary`
- `data-krab-boundary-state`
- Console diagnostics on mismatch/fallback paths

## Extension guidance

When changing hydration internals:

1. keep all browser API calls fallible.
2. preserve boundary-level isolation (avoid global hydration abort).
3. keep diagnostics structured and stable for triage.
4. re-run targeted wasm/client checks.
