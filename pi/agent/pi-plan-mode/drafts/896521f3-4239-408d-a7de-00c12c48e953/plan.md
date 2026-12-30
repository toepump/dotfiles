# Godot Composition Node-Count Question (No Changes)

## Goal

Answer a design sanity check about node-heavy composition in Godot. The user confirmed this is informational only — no implementation work is requested.

## Non-Goals

- No refactors, doc additions, or component conversions.
- No changes to `Health`, `HurtBox`, or `entities/shared_components/`.

## Outcome / Guidance Recorded

- Many small behavior nodes are idiomatic in Godot and match this project's existing `shared_components` pattern.
- Per-node overhead is small (hundreds of bytes to ~1 KB with a GDScript instance, near-zero per-frame cost if no process callbacks are defined). Real costs concentrate in physics shapes (`Area2D`), canvas items (`Node2D`), and tree churn/instantiation for mass-spawned objects.
- Rules of thumb: 10–50 nodes per entity normal, hundreds–low thousands in the tree normal, 10k+ signals a design smell; act on profiler/interaction symptoms rather than the node counter.
- `Health` as a plain `Node` is fine and consistent; `Resource` / `RefCounted` are valid alternatives for pure-data components but are a modeling choice, not a performance win.

## Verification

- None required; no files changed.
