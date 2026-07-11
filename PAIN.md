# PAIN log — mere-calc (a JIT-pain probe)

Built to answer: **does Mere need an LLVM JIT so that runtime-supplied code
runs fast?** mere-calc parses a numeric expression at runtime and evaluates
it over CSV rows — the per-row eval of runtime code is exactly the workload
a JIT would target.

## J1 🟢→❌ The JIT pain is much weaker than it first looked

The naive probe (an earlier microbenchmark) suggested ~1000×: interpreting a
runtime expression vs native. But that number was an artifact of *double
interpretation* — the **Mere interpreter** running a **tree-walk** of the
expression. Two things collapse it:

1. **AOT-compile the interpreter.** mere-calc itself compiles to native via
   `mere -c | clang`. Its tree-walk then runs as native code, so a
   runtime-supplied expression is evaluated at ~native speed already — no
   JIT involved.
2. **Real tools are I/O-bound.** On 2,000,000 rows, the wall-clock is the
   same (~20–30 ms) whether the expression is `c0`, `(c0*c0 + 3*c1) - 7`,
   or a deeply nested tree. Expression complexity has **no measurable
   effect** — parsing rows + printing results dominates; the eval is noise.

Measured (2M rows, native `-O2`):

| expression | time |
|---|---|
| `c0` (trivial) | ~30 ms |
| `(c0*c0 + 3*c1) - 7` | ~20 ms |
| `((((c0+c1)*c0)-c1)*((c0+7)-c1))` (deep) | ~30 ms |

**Conclusion:** for this class of tool, a JIT buys ~nothing. AOT-compiling
the tree-walk interpreter (which Mere's C backend does trivially) already
recovers the speed, and the residual eval cost is lost in I/O.

**Where a JIT *would* still matter (narrow):** runtime code that is
compute-bound with negligible I/O, run an enormous number of times over
in-memory data (a runtime-defined numeric/simulation/query kernel). Even
then the win over an AOT tree-walk is a modest constant factor, not orders
of magnitude. So the JIT is **not** dogfood-justified on this evidence.

The clearer LLVM-justifying pain is **guaranteed tail calls (`musttail`)**,
not JIT — see the mere repo's `aidocs` note 65.

## Incidental: single-char top-level name collides with a prelude param

While building, `let f = fn (x) -> …` at top level generated broken C
(clang: "called object type … is not a function") because the prelude's
`list_fold` has an internal parameter `f`. Same family as the `main` /
`join` shadowing bugs; worked around by renaming. (Recorded upstream in
aidocs note 65.)
