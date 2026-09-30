# Macro System (`krab_macros`)

## Purpose

[`krab_macros`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/lib.rs) contains compile-time transforms for Krab view syntax, island generation, and server functions.

*New in 0.6.0:* `lib.rs` is split into
[`view.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/view.rs),
[`island.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/island.rs) and
[`server.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/server.rs). No public API change from the split.

## Main macros

- [`view!`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/view.rs): declarative HTML-like syntax to `krab_core::Node`
- [`#[island]`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/island.rs): generates server/client dual behavior and hydration registration
- [`#[server]`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_macros/src/server.rs): server functions — the handler on the server, a fetch stub in the browser. *New in 0.6.0:* `#[server(stream)]` compiles for `wasm32`, where the call returns `krab_core::server_fn::ServerEventStream`; in 0.5.0 its client stub failed to compile

## `view!` syntax

Lowercase tags are HTML elements. `<Show>` and `<For>` are built-in control-flow
tags ([ADR 0008](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0008-view-control-flow-tags.md)).

*New in 0.6.0:*

- **Component tags** ([ADR 0013](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0013-view-component-tags.md),
  superseding ADR 0006). A tag whose last path segment starts with an uppercase
  letter is a component call: `<Card title="x" count={n}>…</Card>` calls
  `Card(CardProps { .. })`. Path tags (`<ui::Card/>`) work; content between the
  tags is passed as `children: Node`; a bare `..` fills omitted props from
  `Default`. The closing tag must repeat the opening path exactly. `#[island]`
  components work as tags. A capitalised tag used to be a compile error, so no
  existing code changes meaning.
- **Reactive attributes** ([ADR 0015](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0015-reactive-attributes.md)).
  An attribute whose value is a closure literal (`disabled={move || busy.get()}`)
  expands to `Attribute::dynamic` and re-evaluates in the browser; `bool` means
  presence, `Option` means optional, and `value`/`checked`/`selected` also
  update the live DOM property. SSR renders the current value. Any other value
  keeps the old `Attribute::new` expansion.
- **`<Suspense fallback={…}>`** ([ADR 0016](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0016-suspense-boundaries.md)).
  A third built-in control-flow tag; `fallback` is required. It expands to
  `krab_core::suspense::suspense(fallback, || children)`, so resources created
  inside register with the boundary. Under `render_to_stream` a boundary whose
  resources have server loaders streams out of order
  ([ADR 0017](https://github.com/ManirajKatuwal/krab-pub/blob/main/docs/adr/0017-progressive-streaming-ssr.md)).
- `Show`, `For` and `Suspense` are reserved single-segment names; a user
  component with one of those names is reached through a path (`<ui::Show/>`).
- `<script>` and `<style>` children are emitted as raw text (breakout sequences
  neutralised), not entity-escaped. In 0.5.0 a script containing `=>` or `&&`
  reached the browser escaped and did not parse.

Code that builds `krab_core::Attribute` with a struct literal, or matches
`krab_core::Node` exhaustively, needs updating for 0.6.0 — see
[Core Runtime](Core-Runtime#8-rendering-nodes-suspense-streaming).

## Island generation model

- Server path wraps rendered output with `data-island` and serialized `data-props`.
- Web path registers a hydrator in inventory for runtime island resolution.
- The halves are selected on the `web` feature **of the crate that defines the
  island**, so that crate is the one built for `wasm32` — see
  [Client Hydration](Client-Hydration#islands-live-in-your-crate-not-in-krab_client).

Generated shape summary:

1. Original function is split into internal implementation + cfg-gated wrappers.
2. Server wrapper serializes props and emits island metadata attributes.
3. Client wrapper executes local render path.
4. Hydration factory function is registered for runtime lookup.

*New in 0.6.0:* every `#[island]` body runs in its own
context scope (an `Owner`), so `provide_context` inside one island is visible
to its descendants and not to its siblings.

## Safety behavior

- Prop decode handled with fallible `match` in generated hydrator (no panic on malformed props).
- Decode failures return a boundary-marked fallback node and emit diagnostics.

Contract invariants:

- island name in markup must match registered inventory entry.
- prop schema drift must degrade locally, never crash whole hydrate pass.
- fallback node must be deterministic for operational visibility.

## Extension guidance

When extending macro output:

1. keep generated code panic-free for decode and boundary paths.
2. maintain cfg split correctness (`web` vs non-`web`).
3. preserve backward-compatible attribute conventions unless coordinated.
4. update docs/tests for generated AST shape changes (`cargo test -p krab_macros` runs the trybuild compile-fail suite).

## Related runtime

- Hydration consumer: [`krab_client/src/hydration.rs`](https://github.com/ManirajKatuwal/krab-pub/blob/main/crates/framework/krab_client/src/hydration.rs)
