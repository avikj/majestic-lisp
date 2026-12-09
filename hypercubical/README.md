# hypercubical/

the evaluator core of majestic lisp as a total, checked function in hypercubical, the language of
the hyperactivity toolchain. its laws are proved for every value, and it reproduces the rust
interpreter form for form. nothing outside this directory is touched.

| file | what it is |
|---|---|
| `eval.hypercubical` | `maj_eval` / `maj_apply` / `maj_apply_closure` / `maj_bind` and the environment functions of `core/environment.rs`, over majestic's own objects |
| `laws.hypercubical` | the laws, and the rust interpreter's outputs as certificates |
| `PROOF.txt` | the exact command and the checker's output |

what is modelled, in `maj_eval`'s order:

- errors and self-evaluating objects. `maj_literalp` counts: a proper list headed by `lit` is
  self-evaluating.
- symbols: the lexical environment first, then the global one.
- `quote`, and `if` with exactly three forms.
- `fn`, building majestic's own `(lit closure <env> <lambda-list> <body>)`.
- `do`, `and` and `or`.
- application. arguments are evaluated left to right, and the first error wins.
- closure application as `maj_apply_closure` does it. fewer arguments give back a curried
  closure. none at all is "Cannot curry function without arguments". too many is "Too many
  arguments in function call". the body runs as an implicit `do` in
  `maj_env_union(extenv, lexenv)`.
- lambda lists: proper, dotted (`(x . rest)`) and a bare symbol.
- the primitives `cons car cdr eq list + - * =`.

not modelled: quasiquote, `mac`, `def`/`set`, `while`, `letrec`, `unwind-protect`, `apply`,
destructuring, strings, characters and floats. numbers are naturals.

## what is proved

for every value:

- `quote-is-identity`: `'x` is `x` for every object.
- `identity`, `k-combinator`: `((fn (x) x) n)` is `n`, and `(((fn (x) (fn (y) x)) a) b)` is `a`.
- `curry-full`, `curry-partial`, `curry-closure`: `((fn (x y) (cons x y)) a b)` and
  `(((fn (x y) (cons x y)) a) b)` are both `(a . b)`. one argument short gives exactly
  `(lit closure ((x . a)) (y) ((cons x y)))`.
- `caller-binding-visible`: `((fn (f) ((fn (z) (f)) n)) (fn () z))` is `n` for every `n`. because
  of `maj_env_union(extenv, lexenv)`, a body sees its caller's bindings for names it does not
  bind itself. in a purely lexical lisp this would be "z is unbound". changing `env-union` to the
  closure's environment alone makes this law and the rust certificate fail.
- `too-many`, `no-curry-from-nothing`, `if-needs-else`: the three errors, for every argument.
- `if-nil`, `if-t`, `do-last`, `and-last`, `or-first`.

against the rust, `agrees-with-the-rust`: 24 forms, each evaluated by
`majestic-lisp -s -q -e '(print <form>)'` built from f3096f5, give the same object here. they
include factorial 10 = 3628800 and fib 15 = 610 by self-application, currying, rest arguments,
and each error.

## run it

with a hyperactivity checkout at `$HX` and `make build/cubical` done there, from any scratch
directory (the checker writes its store into the working directory):

```sh
CUBICAL_NOCACHE=1 $HX/build/cubical --read $HX/lib/core.hypercubical /path/to/majestic-lisp/hypercubical/laws.hypercubical
```

the last line reads `286 passed, 0 failed`. 189 of those are the core. the proof was checked with
the hyperactivity toolchain, and its output is in `PROOF.txt`.

## license

mit, as the rest of majestic-lisp (`LICENSE`).
