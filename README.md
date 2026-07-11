# mere-calc

An awk-lite: evaluate a numeric expression over CSV rows, written in
[Mere](https://github.com/merelang/mere).

```bash
mere -c main.mere > calc.c && clang -O2 calc.c -o mere-calc
printf '4,10\n2,5\n' | ./mere-calc '(c0*c0 + 3*c1) - 7'   # -> 39 / 12
```

Columns are `c0`, `c1`, …; operators `+ - * /` with parens and precedence.
The expression is parsed at runtime (argv) into an AST and tree-walked per
row.

## Why it exists

Built as a **probe for the "JIT" pain** (does Mere need an LLVM JIT for
runtime-supplied code?). The hypothesis: evaluating a runtime expression
would be far slower than native, so a JIT that compiles the expression to
machine code would be a big win.

**The probe disproved the hypothesis.** Findings are in [PAIN.md](./PAIN.md);
the short version: an AOT-compiled tree-walk interpreter (this program via
`mere -c | clang`) evaluates runtime expressions at effectively native
speed, and a real tool is I/O-bound anyway — so a JIT would buy nothing
here. mere-calc survives as a small, honest tool.
