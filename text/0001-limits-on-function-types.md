- Status: stable, in 2027.1.1
- Number: 0001
- Author: Eyusd
- Edition: 2027, as an additive change
- Pull request: none yet
- Tracking issue: none yet

# Limits on function types

## Summary

A function type may carry a `without` clause, as in `fn(inout Buffer) without {alloc, locks}`. A
value of that type is checked, where it is made, to stay within the limits for everything its
call runs, including the function values it calls in turn. A call through such a value is then
known to stay within them, so code limited by `without` can call a stored callback and keep its
promise, and a call through a stored value whose type says `without div` is no longer a site of
`div`.

## A plain example

```stilt
module audio
  without panic

pub type Engine = {
  buffer: List<f32>,
  on_block: fn(inout List<f32>) without {alloc, locks, div},
}

/// Fills one block and hands it to the callback. Runs on the real-time thread, where an
/// allocation or a lock can miss the deadline.
pub fn render(inout engine: Engine) without alloc, locks, div {
  for i in 0..engine.buffer.len() { engine.buffer[i] = 0.0 }
  engine.on_block(inout engine.buffer)
}

pub fn gain(g: f32) -> fn(inout List<f32>) without {alloc, locks, div} {
  |inout block| { for i in 0..block.len() { block[i] = block[i] * g } }
}
```

```stilt
module main

fn main() / io {
  var engine = audio.Engine { buffer: [0.0; 64], on_block: audio.gain(0.5) }
  audio.render(inout engine)
  var log = List.new()
  engine.on_block = |inout block| { log.push(block[0]) } //~ ERROR E0204
}
```

What it does: `render` keeps its promise for every callback a user can store. `stilt show
audio.render` prints `without alloc, locks, div` with no site, and the call
`engine.on_block(…)` shows the limits of the field's type. The closure in `main` is rejected
where it is written, since `log.push` may allocate and the field's type says `without alloc`.

What goes wrong without the feature: today the field's type is `fn(inout List<f32>)`. `render`'s
`without alloc, locks` holds of `render`'s own source only, which is the meaning
[facts.calls-through-function-values](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.calls-through-function-values)
gives it, so the closure in `main` is accepted and allocates on the real-time thread, and
nothing shows it. And `render` can't say `without div` at all, since a call through a stored
function value is always a site of `div` ([facts.div](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.div)).
The library's only recourse is a comment.

## Motivation

The attribution rule is sound and it is the right default: every allocation belongs to the
source text that holds it, so `List.fold` keeps its caller's limits whatever it is given. What
the rule can't express is a library that runs code it didn't write in a context it controls,
where the limit is a property of the context, not of anyone's source:

- **Real-time and interrupt code.** An audio callback, a game loop's per-frame hook, a signal
  handler in the systems tier: `without alloc, locks`.
- **Workers.** A task pool that runs submitted jobs on its threads wants them `without locks`, so
  that no job can deadlock the pool.
- **Comparators and hash functions** stored in a collection: `without panic, div` makes the
  collection's own `without panic, div` mean something.
- **Event handlers** stored in UI state that must not touch the file system:
  `escaping on_click: fn() / io without {fs, net}`.

Each of these is a stored function value, which is where facts stop today. The feature is not
a way to put inferred facts into types: no fact is ever inferred into a type, and a function
type with no clause means what it means today. A limit is written by the author who needs it,
where a reader needs it to check the function alone.

## The rules

### Grammar ([syntax.types](https://github.com/stilt-lang/stilt/blob/main/reference/03-syntax.md#syntax.types))

```diff
-fn_type     = "fn" [ "<" list1(fn_generic) ">" ] "(" list(param_type) ")" [ "->" type ] [ "/" row ] ;
+fn_type     = "fn" [ "<" list1(fn_generic) ">" ] "(" list(param_type) ")" [ "->" type ] [ "/" row ] [ limits ] ;
```

```diff
+<a id="syntax.function-type-limits"></a>
+A `without` after a function type gives the limits to the innermost function type that has none
+yet, as a `/` gives a row ([syntax.rows](#syntax.rows)). In a function's signature, a
+`without` after the result type limits the function, never its result type. So in
+`fn f() -> fn() without alloc { … }` the limit is `f`'s, and a result type that is a limited
+function type is named by a type alias: `fn f() -> Callback`.
```

### Types ([declarations.function-types](https://github.com/stilt-lang/stilt/blob/main/reference/10-declarations.md#declarations.function-types))

```diff
+<a id="declarations.function-type-limits"></a>
+A function type may name **limits**, the limits that a function's `without` clause takes
+([declarations.limits](#declarations.limits)), except `unsafe`. A limit named twice is E0202, as in a function's clause. Two
+function types are equal only when they name the same limits, in any order, so
+`fn() without alloc, panic` is `fn() without panic, alloc`, and neither is `fn()` or
+`fn() without alloc` (E0311). A function type's limits take no part in type inference: they
+are read from what is written, never inferred.
```

### Facts ([Inferred facts and limits](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md))

```diff
+<a id="facts.stored-calls"></a>
+A call through a **stored** function value is a call through a function value other than those
+that [facts.div](#facts.div) lists as adding nothing: a non-escaping parameter, a closure literal
+where it is written, and a bound in generic code. A stored function value passed to a
+non-escaping parameter counts as a call through it, at the argument. A performance of an
+operation counts as a call through a stored value whose type names no limit
+([handlers.implicit-effects-and-capabilities](12-effects.md#handlers.implicit-effects-and-capabilities)).
+The stored calls of a function are a fact, inferred as the implicit effects are: a function
+has those of its own body and those of every function it names, each with the limits of the
+called value's type. `stilt show` prints each one, with those limits.
```

```diff
+<a id="facts.limited-function-values"></a>
+A value whose type names a limit `L` is checked where it is made. That place is:
+
+- a closure literal whose expected type names `L` ([types.expected-types](07-types.md#types.expected-types)):
+  its body holds no site of `L`, as a function limited by `without L` holds none
+  ([facts.without](#facts.without)), and no stored call through a value whose type doesn't name
+  `L`;
+- a function or method named as a value whose expected type names `L`: the function has no fact
+  `L` and no stored call through a value whose type doesn't name `L`.
+
+Each operation that breaks this is E0204 at the operation, or at the name, and its message names
+the type that holds the limit. A value of a limited function type is made nowhere else: any other
+expression has a type whose limits are written, and E0311 compares them as types.
```

```diff
 <a id="facts.calls-through-function-values"></a>
 A call through a function value adds no implicit effect, no `locks` and no capability. They are
 counted where the closure literal is written, or where the named function is referenced
 ([facts.inference](#facts.inference)). …

-`div` is the one exception: a call through a stored function value is a site of `div` ([facts.div](#facts.div)).
+`div` is the one exception: a call through a stored function value is a site of `div`, unless the
+value's type names the limit `div` ([facts.div](#facts.div), [facts.limited-function-values](#facts.limited-function-values)).
```

```diff
 <a id="facts.div"></a>
 …
-- a call through a function value, at the call, other than the calls below that add nothing. …
+- a call through a function value, at the call, other than the calls below that add nothing and
+  calls through a value whose type names `div`. …
```

The meaning of `without` on a declaration doesn't change: it limits the code's own source, and
`List.fold` keeps its caller's limits. What changes is that a call through a value whose type
names `L` is known to stay within `L`, since every place that made the value was checked.

### Interactions

- **Inference.** None. Type checking reads limits as written, and the facts layer checks them,
  so a body's types still depend on no other body, and an edit to a closure's body re-checks no
  caller's types (goal `body-edits-recheck-one-body`).
- **Effects.** A limit is not an effect, and `/ row` and `without` are independent. A
  non-escaping parameter's row still passes its argument's effects through; its limits don't
  pass through, they bind the argument.
- **Modes.** None.
- **Capabilities.** `without fs` on a function type promises that the value reaches no file at
  all, including through what it calls: this is the one place where a capability limit covers
  code beyond its own source, and `stilt show` says so.
- **Versions.** A function type's limits are part of the signatures that hold it. Adding one to
  a parameter's type breaks callers whose arguments can't meet it, and removing one breaks code
  that relied on it, so both are major changes ([versions.facts-in-api](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.facts-in-api)).
- **Standard library.** No function of `std` changes in this RFC. A follow-up may limit
  `std.par`'s callbacks with `without locks`, which is a change to the library's contract.
- **Builds.** None. A limit is a promise, not a strategy.

### Conformance tests

- `facts/limited_function_types.lt`: a closure literal, a named function and a value of a type
  with more limits, each accepted; `render` above accepted with `without div`.
- `facts/limited_function_types_rejected.lt`: a closure that allocates; a named function that
  panics; a closure that calls an unlimited stored value; a stored value passed on to a
  non-escaping parameter; each E0204.
- `types/function_type_limits_equality.lt`: limits in any order equal; different limits E0311;
  a repeated limit E0202.
- `syntax/function_type_limits.lt`: the parse trees of limited types in parameters, fields,
  type arguments and aliases, and a signature whose trailing `without` limits the function.

## The error tax

**A closure that breaks the limit of the type it is given.**

```text
── FACT BEYOND A `without` LIMIT ─────────────────────── main.lt:7:43  [E0204]

This closure allocates, through `List.push`, but `Engine.on_block`'s type says
`without {alloc}`:

  7 │   engine.on_block = |inout block| { log.push(block[0]) }
    │                                     ^^^^^^^^^^^^^^^^^^

A value of that type runs where its caller promised not to allocate. Keep
the closure within the limit, or store it in a field of another type.
```

**A function named as a value whose facts break the limit.**

```text
── FACT BEYOND A `without` LIMIT ─────────────────────── main.lt:3:42  [E0204]

`normalize` may panic, at line 12, but `Compare` says `without panic`:

  3 │   let byname = Sorted.new(compare: normalize)
    │                                    ^^^^^^^^^

Use a function that can't panic, as one that compares with `get` and a
fallback instead of an index.
```

**Wrapping a stored callback whose type names fewer limits.**

```text
── FACT BEYOND A `without` LIMIT ─────────────────────── main.lt:5:16  [E0204]

This closure calls `self.hook`, whose type `fn()` doesn't say `without alloc`,
but `Engine.hook`'s type says `without {alloc}`:

  5 │   let cb = || self.hook()
    │               ^^^^^^^^^^^

Nothing shows what `self.hook` does. Give the field `hook` the type
`fn() without alloc`, so that whatever is stored there was checked.
```

**Passing a value of a type with other limits.**

```text
── MISMATCHED TYPES ─────────────────────────────────── main.lt:9:28  [E0311]

This is `fn() without alloc, panic`, and `Engine.on_block` needs
`fn() without alloc`:

  9 │   engine.on_block = strict
    │                     ^^^^^^

A function type's limits are part of the type. Wrap the value in a closure,
which is checked against the limits it is given:

  9 │   engine.on_block = || strict()
```

No new code: each mistake is a fact beyond a limit, or two types that differ, and the existing
homes, `facts.without` and `types.mismatch`, gain the new sources.

## Compatibility

- **No program changes meaning.** No function type is limited today, and the grammar change
  accepts only text that was a syntax error.
- **Edition 2027,** additive. `stilt migrate` has nothing to rewrite.
- **API.** A package's API now holds the limits written on the function types in its
  signatures, which `stilt diff` compares as types.
- **The new fact.** Stored calls are a new inferred fact, shown by `stilt show`. No `without`
  names it, so it is not part of a package's API ([versions.limitable-facts](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.limitable-facts)).

## Alternatives

- **Do nothing.** Keep the attribution rule as the only meaning of a limit. The real-time,
  worker and comparator cases stay comments, and every stored call stays `div`.
- **Make every `without` cover calls through function values.** It would break `List.fold`
  under `without alloc`, which the attribution rule exists to allow, and every higher-order
  function would need its callers' limits as row-like variables. Rejected for the same reason
  that row variables on every higher-order function were.
- **Infer the limits of function types.** It would put inferred facts into types, so editing a
  closure's body would re-check its callers' types, which `body-edits-recheck-one-body`
  forbids.
- **Subtyping between limited types,** so that `fn() without alloc, panic` passes where
  `fn() without alloc` is expected. More convenient, but Stilt has no subtyping anywhere today,
  and inference with it is a new rule of the type system. The wrapping closure, which the
  diagnostic offers, costs one line and is free after inlining. Left open below.
- **A separate keyword,** such as `nogc fn` or `realtime fn`. Rejected as every per-fact keyword
  was: one clause limits every fact.

What the winner gives up: a function type now has a part that inference never fills, so a
programmer who wants it writes it, usually once, in the type of a record's field.

## Settled at acceptance

- **No subsumption.** Two function types are equal only with the same limits. A value of a type
  with more limits passes through a wrapping closure, which E0311's message offers.
- **Every limit but `unsafe`** may stand on a function type, `copy` included, as in a
  function's clause.

## Settled while writing the Reference

- **Braces, always.** The limits are contextual keywords, and so are names elsewhere: a parameter
  may be called `alloc` or `clock`. With bare commas, `fn(cb: fn() without alloc, clock: Clock)`
  can't be read without looking past the comma. A function type's limits are therefore always in
  braces, `fn() without {alloc, locks}`, as a row of several effects is. `without` followed by a
  limit stays a function's clause, so `fn f() -> fn() without alloc { … }` keeps its meaning, and
  `fn f() -> fn() without {alloc} { … }` limits the result type. The examples above are written
  in this form; the diffs in "The rules" are superseded by the Reference.
- **A closure may not call a parameter of the function around it** that its limits don't cover:
  that callback was given to the outer function, not to the closure's caller, so the promise
  would otherwise be false.
- **Stilt has no type aliases** (`declarations.no-aliases`). The examples above write limited
  function types out, or keep them in a record's field; the diffs' mentions of an alias are
  superseded. A closure checked against a limited type may call its own parameters, and a
  variant's constructor named as a value has a type with no limits.
- **Stored calls are part of the API,** for each limit they are open for, since a function named
  as a limited value needs none.

## Unresolved questions

- **Before release:** limits on handler types, so that performing an operation can stay within a
  limit; this RFC counts every performance as an unlimited stored call.
- **Before release:** whether `std.par` and `std.task` should limit their callbacks, in a
  separate RFC.
