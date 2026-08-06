# VENDORED UPSTREAM — not Asolaria code

**This repository is a fork of a third-party project, used as an external service.**

| | |
|---|---|
| upstream | https://github.com/akitaonrails/ai-memory |
| licence | MIT (retained unchanged) |
| author | Fabio Akita |
| this copy | a fork carrying one operator merge (`acer/prism-comb-0loss-2026-07-01`) |

## How it is actually used

Per `bigpickle-rebuild/docs/ai-memory.md` (bilateral canon 2026-05-25): ai-memory v0.1.3+ runs as
a **server on acer**, with liris connecting as an **MCP client**; integration on the Asolaria side
is a `.ai-memory.toml` marker file plus config. The documented install step clones **upstream**:

```
git clone https://github.com/akitaonrails/ai-memory D:\ai-memory
```

So the code that ran was upstream's, not this fork's. This fork is a snapshot. The operator's own
backlog records the intended direction as contributing **up** ("upstream kimi-code hooks to
akitaonrails/ai-memory"), not diverging.

## Scope of the operator toolchain rule

The operator standard — **Rust 1.81 with clippy, integer/ternary arithmetic only, never float** —
governs Asolaria code. Measured 2026-08-06:

- **2 of 107 `.rs` files** carry operator naming; the other 105 are upstream.
- **All 66 `f32`/`f64` sites are in upstream files** — `store/reader.rs` (25),
  `llm/embedding.rs` (10), `store/decay.rs` (9), `consolidate/sweep.rs` (5), and single digits
  elsewhere. **Zero in the operator's two files.**
- Upstream declares `edition = "2024"` and **`resolver = "3"`**; resolver 3 alone requires
  rustc **1.84+**, independent of the edition. Landing 1.81 would require changing both.
- Checked and worth recording: **no edition-2024-only syntax is used** — no `gen` blocks, no
  C-string literals, no `#[unsafe(...)]` attributes, no `static mut` references. `Cargo.lock` is
  committed, so dependency MSRVs cannot drift. An edition downgrade would therefore be a manifest
  change plus behavioural review, not a syntax rewrite — should it ever be wanted.

**Ruling: out of scope, deliberately, in writing.** The service is consumed over MCP; its
internals are not the Asolaria substrate. Converting 66 upstream sites would change nothing that
executes and would break the ability to pull upstream fixes.

If Asolaria ever runs this code rather than talking to it, the integer/ternary layer belongs in a
crate the operator owns.

Operator: Jesse Daniel Brown. Declared 2026-08-06.
