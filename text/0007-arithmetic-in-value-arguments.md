- Status: accepted
- Number: 0007
- Author: Eyusd
- Edition: 2027, as an additive change
- Pull request: none yet
- Tracking issue: none yet

# Arithmetic in value arguments: in constants, not in types

## Summary

A value argument stays a literal, a constant or a parameter: this RFC looks at `Array<T, n + 1>`,
defines it completely, and declines it, because its cost is out of proportion to its use. It
proposes the part that programs do need, which is cheap: a constant's value may use the integer
operators, as `const CELLS: i64 = ROWS * COLS` does, and `CELLS` is already a value argument.

## A plain example

```stilt
use std.array

const ROWS: i64 = 3
const COLS: i64 = 4
const CELLS: i64 = ROWS * COLS

type Board = { cells: array.Array<i64, CELLS> }

fn at(b: Board, row: i64, col: i64) -> i64 { b.cells[row * COLS + col] }

fn main() / io {
  var b = Board { cells: array.fill(0) }
  b.cells[1 * COLS + 2] = 7
  print("{at(b, 1, 2)} {b.cells.len()}")
}
```

What it does: it prints `7 12`. `CELLS` is computed while the program is checked, and
`Array<i64, CELLS>` and `Array<i64, 12>` are one type.

What goes wrong without the feature: `ROWS * COLS` is E0326, *constant's value isn't a constant
expression*, whose help says to write the value itself. So you write `const CELLS: i64 = 12`. Later
someone sets `ROWS` to 4 and leaves `CELLS`. The program still checks, and `at(b, 3, 0)` panics with
`bounds`.

## Motivation

Two different needs are called "arithmetic on sizes":

- **A size computed from constants**: a board's cells, a buffer of `2 * BLOCK`, a mask of `1 << BITS`, a
  timeout of `10 * 60`. Constants everywhere hold these, in arrays or not. The error index's own
  example for E0326 is `const TIMEOUT: i64 = 10 * 60`, the mistake that people make.
- **A size computed from a parameter**: a function that takes an `Array<T, n>` and gives an
  `Array<T, n + 1>`.

The first is what this RFC gives. The second is what it declines. In the main repository,
`Array` appears in none of the 35 files of `examples/`. In the 121 of `bench/`, two types hold an
array, and neither has a function that changes a size. No issue asks for one.

What it is not for: computing anything else in a constant. Calls, strings, `bool` operators and
floats stay out.

## The rules

```diff
 <a id="declarations.constant-expressions"></a>
 A constant's value is a **constant expression**, built only from these parts:
 
 - literals, with no interpolation in a string literal
 - unary `-`
+- the integer operators, on constant expressions of integer types ([declarations.constant-arithmetic](#declarations.constant-arithmetic))
 - tuples, lists, records and variants whose parts are constant expressions
 - other constants
 
-Arithmetic, a call, a field access, a block, an `if`, a closure, a function named as a value or anything else in it is E0326, *constant's value isn't a constant expression*.
+Arithmetic on floats, a comparison, an operator of `bool`, a call, a field access, a block, an `if`, a closure, a function named as a value or anything else in it is E0326, *constant's value isn't a constant expression*.
```

```diff
+<a id="declarations.constant-arithmetic"></a>
+The integer operators of a constant expression are `+`, `-`, `*`, `/`, `%`, `+%`, `-%`, `*%`, `<<`, `>>`, `&`, `|`, `^` and the bitwise `!`. Each gives what it gives in a body ([Numbers](06-numbers.md)). It is computed while the program is checked, once for each constant, and that computation is no use of the constant's value. An operation that would panic there is E0355, *constant that has no value*, at the operation. So `const BYTE: u8 = 200 + 100` is E0355, whether or not the program uses `BYTE`. Naming a constant whose own value panics, as an operand, is E0355 at the name.
+
+A unary `-` that is no operand of these operators keeps the rule of [declarations.constant-evaluation](#declarations.constant-evaluation).
```

```diff
 <a id="declarations.constant-evaluation"></a>
-A constant is evaluated when the program first uses its value, and only then. Its value can panic only where a unary `-` overflows ([numbers.integer-panics](06-numbers.md#numbers.integer-panics)).
+A constant is evaluated when the program first uses its value, and only then. Its value can panic only where a unary `-` that is no operand of an integer operator overflows ([numbers.integer-panics](06-numbers.md#numbers.integer-panics)).
```

```diff
 <a id="generics.value-arguments"></a>
-Arithmetic, as in `Array<i64, n + 1>`, is a syntax error (E0100).
+Arithmetic isn't one of these. `Array<i64, n + 1>` and `Array<i64, ROWS * COLS>` are syntax errors at the operator (E0100). A constant can hold the second, as `const CELLS: i64 = ROWS * COLS` does ([declarations.constant-arithmetic](10-declarations.md#declarations.constant-arithmetic)).
```

```diff
 <a id="facts.known-signs"></a>
-A **literal constant** is a constant item, or a constant of an inherent impl, whose value is written as an integer literal, with or without a `-`.
+A **literal constant** is a constant item, or a constant of an inherent impl, whose value is written as an integer literal, with or without a `-`, or by the integer operators from integer literals and literal constants ([declarations.constant-arithmetic](10-declarations.md#declarations.constant-arithmetic)).
```

### Interactions

- **Inference.** None. A constant's type is written, and each operand takes its type from it as in a
  body.
- **Facts and `without`.** An operator in a constant adds no fact where the constant is named, since it
  can't panic at run time. With the last diff, a loop over `0..CELLS` proves the index of an
  `Array<T, CELLS>` as one over `0..12` does.
- **Type equality.** Unchanged: value arguments compare by value
  ([generics.equal-types](https://github.com/stilt-lang/stilt/blob/main/reference/07-types.md#generics.equal-types)), and a constant given as one is already computed during the check
  ([generics.constant-arguments](https://github.com/stilt-lang/stilt/blob/main/reference/07-types.md#generics.constant-arguments)).
- **The grammar.** None. A constant's value is parsed as an expression in every case.
- **Time.** Each constant is computed once, in one operation for each operator that is written. Cycles
  stay E0327 ([declarations.constant-cycles](https://github.com/stilt-lang/stilt/blob/main/reference/10-declarations.md#declarations.constant-cycles)).

### Tests

- `declarations.constant-arithmetic`: every operator at each width's edges, on literals, constants and
  constants of an impl. Then the rejected ones: each operation that would panic, E0355 at the
  operation, used or not; a constant whose `-` overflows, named as an operand.
- `declarations.constant-expressions`: `1 + 2` is accepted, so `non_constant_initializers.lt` loses the
  line that rejects it. A float operator, a comparison and a call inside an operand stay E0326.
- `generics.value-arguments`: a constant with arithmetic as an argument, equal to its value written
  out; the two syntax errors.
- `facts.known-signs`: a loop to a computed constant, `without panic`.

## The error tax

**Arithmetic on a parameter.** The message says what to write, where today's says "Unexpected `+`":

```text
── SYNTAX ERROR ────────────────────────────────────────── main.lt:3:75  [E0100]

A value argument is a literal, a constant or a parameter, never `n + 1`:

  3 │ fn push<T, n: i64>(a: array.Array<T, n>, x: T) -> Option<array.Array<T, n + 1>> {
    │                                                                           ^

Give the result's size a parameter of its own, `m: i64`, and make the array with
`array.from_list`, which gives `None` unless the list has `m` elements.
```

**Arithmetic on constants, in the argument itself:**

```text
── SYNTAX ERROR ────────────────────────────────────────── main.lt:6:45  [E0100]

A value argument is a literal, a constant or a parameter, never `ROWS * COLS`:

  6 │ type Board = { cells: array.Array<i64, ROWS * COLS> }
    │                                             ^

Declare a constant for it, `const CELLS: i64 = ROWS * COLS`, and write `CELLS`.
```

**A constant out of its type's range:**

```text
── CONSTANT THAT HAS NO VALUE ──────────────────────────── main.lt:2:20  [E0355]

`BLOCK * 256` is 65,536, and a `u16` holds at most 65,535:

  2 │ const BYTES: u16 = BLOCK * 256
    │                    ^^^^^^^^^^^

Give the constant a wider type, as `u32`.
```

**A call in a constant** stays E0326, whose help changes:

```text
── CONSTANT'S VALUE ISN'T A CONSTANT EXPRESSION ────────── main.lt:3:19  [E0326]

A constant can't call a function:

  3 │ const AREA: i64 = SIDE.pow(2)
    │                   ^^^^^^^^^^^

A constant is built from literals, other constants and integer operators. Write
`SIDE * SIDE`, or compute it in a function.
```

E0355 is a code to add. Its home is declarations.constant-arithmetic, its tier core and its phase
types. The first two messages need no RFC, and can come first.

## Compatibility

- **What breaks:** nothing. Every program that these rules accept and today's reject was E0326.
- **Edition:** 2027. `stilt migrate` has nothing to rewrite.
- **A package's API:** no change. A constant's type is part of it, and its value isn't
  ([versions.outside-api](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.outside-api)).
- **The error index:** the example of E0326 becomes a call, since `10 * 60` is accepted.

## Alternatives

### Arithmetic on parameters: the design

This is the smallest design that would hold together, so that the decision is about something exact.

**What is allowed.** Only for a value parameter of type `i64`, and only linear forms:

```ebnf
size      = [ "-" ] size_term { ( "+" | "-" ) size_term } ;
size_term = INT [ "*" size_name ] | size_name [ "*" INT ] ;
size_name = lower | upper_path ;
```

A `lower` name is a value parameter in scope, and an `upper_path` a constant. `n + 1`, `2 * n`,
`n + m - 1` and `n - k + 1` are sizes. `n * m`, `n / 2`, `n % 8` and a call aren't. No
operator of a size holds a `>`, so a `>` always ends the list of arguments.

**When two types are equal.** Each size has a **normal form**: a constant `c`, and for each parameter
that appears, a coefficient other than 0, both exact integers of no fixed width. Literals and
constants fold into `c`. Two sizes are equal when their normal forms are the same. So `n + 1`,
`1 + n` and `n + 2 - 1` are one size, and `n + 1` and `m + 1` are two. This decides exactly whether two
sizes have the same value for every value of their parameters, since a linear form that is always 0
has only zeros. It takes time linear in what is written, and always ends.

**What inference does.** Unifying two sizes gives an equation between linear forms. The unknowns are
the value parameters of the function that is called, and the caller's own parameters are fixed:

1. With no unknown, the equation holds when both normal forms are the same. Otherwise it is E0311.
2. With one unknown, of coefficient `a`, the unknown is the rest divided by `a`, when `a` divides the
   constant and every coefficient of the rest. Otherwise it is E0311. So `n + 1` against `5` gives
   `n = 4`, and `2 * n` against `5` is an error.
3. With several, the equation waits, and is tried again when one of its unknowns is found. One that
   still waits at the end of the call is E0312.

Each retry has one unknown fewer, so this ends too.

**Overflow.** A size of literals and constants is computed in the check, and one out of the range of
`i64` is E0347. A size with a parameter is computed where the call is made, since a value parameter is
a hidden argument. A result out of range panics there with `overflow`. So the call has the facts
`overflow` and `panic`, unless verification bounds the parameter, as it does where an array of that
size is at hand ([facts.greatest-length](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.greatest-length)).

**Negative sizes.** As they are today when they reach `Array` through a parameter: `n - 1` at `n = 0` makes
a type that no value has ([generics.array-sizes](https://github.com/stilt-lang/stilt/blob/main/reference/07-types.md#generics.array-sizes)). `array.fill` panics and
`array.from_list` gives `None`.

**What the messages say.** A size is shown by its normal form, parameters in the order of their
declaration:

```text
── MISMATCHED TYPES ─────────────────────────────────────── main.lt:7:9  [E0311]

This is an `Array<i64, n + 2>`, and `total` takes an `Array<i64, n + 1>`:

  7 │   total(push(push(a, 0), 0))
    │         ^^^^^^^^^^^^^^^^^^^

── TYPE THAT CAN'T BE INFERRED ──────────────────────────── main.lt:9:3  [E0312]

`split` takes an `Array<i64, n + m>`, so an array of 8 leaves `n` and `m` open:

  9 │   split(a)
    │   ^^^^^

Annotate the result, as `let parts: (Array<i64, 3>, Array<i64, 5>) = split(a)`.
```

### Why it loses

Equality and termination aren't the problem: both are small. These are:

- **A program can have endlessly many sizes.** An `i64` parameter changes the layout of an array, so the
  compiler makes an instance for each of its values. Today a call can only pass a size on, so a
  program has finitely many
  ([compiler internals](https://github.com/stilt-lang/stilt/blob/main/docs/design/compiler-internals.md#value-parameters)). With arithmetic, a function that calls itself at `n + 1`
  needs one instance more at each step. A rule must then refuse a size that grows around a cycle of
  calls. That is an error of the whole program: an edit of one body can put it in another, which
  the goals `generic-bodies-checked` and `body-edits-recheck-one-body` exist to prevent. The other way
  out is frames whose size is known only at run time, a second way to compile every array.
- **It does little alone.** With `Array<T, n + 1>` a type, the body of `push` can still make one only by
  `array.from_list`, which allocates a list and gives an `Option`. To do better, it needs `[..a, x]` with
  a length known in the check, `[x, ..rest]` with a type for `rest`, and exhaustiveness over them. The pattern
  needs `n + 1 ≥ 1`, so it needs `n ≥ 0`, an inequality that value parameters don't carry.
- **Linear forms stop early.** They cover pushing, joining, splitting and a convolution's `n - k + 1`.
  Flattening a matrix is `n * m`, and cutting an array in blocks is `n / 4`. The next request comes at
  once, and equality of polynomials with division has no such simple rule.
- **Equations that wait make worse messages.** Unification answers yes or no where the two types
  meet. A waiting equation fails later, at another argument than the one that is wrong. A receiver's
  type must be known where a method is called
  ([types.known-types](https://github.com/stilt-lang/stilt/blob/main/reference/07-types.md#types.known-types)), so the order of two arguments could decide whether a call checks.
- **Generic code gains facts.** A call at `n + 1` can overflow, so each such function is refused by
  `without overflow` unless the proof is at hand.

What others found:

| Language | State |
| --- | --- |
| Rust | A generic argument may compute from constants, and not from a parameter. The unstable feature for the second is, in the words of a [project goal](https://goals.rust-lang.org/2025h1/min_generic_const_arguments.html), "fundamentally flawed", and is being replaced by a narrower one, unstable too |
| Swift | [SE-0452](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0452-integer-generic-parameters.md) has integer parameters without arithmetic. [SE-0531](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0531-literal-expressions.md), accepted in 2026, adds computation from literals and constants. A [pitch](https://forums.swift.org/t/pitch-dependent-integer-expressions-in-generic-arguments/89170) of August 2026 adds parameters, with `n + m` and `m + n` as different types and no equation solved |
| Haskell | GHC has type-level numbers, and people add a [plugin](https://hackage.haskell.org/package/ghc-typelits-natnormalise) that normalizes them |

Rust and Swift both took the closed case first, as this RFC does.

### What to write instead

A function whose result has another size takes that size as a parameter of its own:

```stilt
use std.array

fn push<T, n: i64, m: i64>(a: array.Array<T, n>, x: T) -> Option<array.Array<T, m>> {
  var xs = a.to_list()
  xs.push(x)
  array.from_list(xs)
}

fn main() / io {
  let a: array.Array<i64, 3> = array.fill(0)
  let b: Option<array.Array<i64, 4>> = push(a, 7)
  let c: Option<array.Array<i64, 9>> = push(a, 7)
  print("{b} {c}")
}
```

It prints `Some([0, 0, 0, 7]) None`. The size is checked when the program runs and not before, and the
call allocates a list. Where the sizes vary more than this, a `List` is the type to use.

### The other alternatives

- **Doing nothing.** Constants stay literals. The cost is the mistake of the first example.
- **Arithmetic on constants in the argument itself,** `Array<i64, ROWS * COLS>`, as Swift's SE-0531 has.
  It needs the grammar of sizes above, in the published grammars too, to save one line. The constant
  has a name that says what the size is.
- **Sizes compared as they are written,** as Swift's pitch has. Nothing is normalized, so `n + 1` from one
  package and `1 + n` from another never meet.
- **A check at each instance,** as C++ and Zig have. An error in a generic function then appears where it
  is called.
- **`comptime` functions in types.** Deciding whether two types are equal would run code.

What the choice gives up: a growing or shrinking array whose size is checked before the program
runs. Take it up again when one of these holds:

- packages publish functions with the second size parameter above;
- typed spreads and rests of arrays are wanted for their own sake;
- Rust or Swift ships arithmetic on parameters, and reports how it went.

## Settled while it was built

The Reference has these rules. Where they differ from the text above, they replace it.

1. **A constant has at most one E0355**, at the first operation in evaluation order that would panic, and none when its
   value has another error.
2. **A unary `-` inside an operand is one of the operations**, so `0 + -LOWEST` is E0355 at the `-`. In no operand, it
   keeps its rule: it panics when the constant is first used.
3. **Naming a constant that has an error of its own is no second error**, in an operand or as a value argument. E0347
   stays for a constant that panics at its first use.
4. **A trait's constant is named on a type in an operand.** On `Self`, in the trait, it has a value for each impl, so it is
   E0326 at the name. On a type parameter it is E0314, in an operand or not, since a constant sees no bounds.
5. **Operands of different types are E0311 alone.** A shift's amount has a type of its own.
6. **A literal constant may use the operators** on integer literals and on other literal constants. A plain
   `const B: i64 = A` still isn't one, as before.
7. **A macro's use in a constant is computed once it is expanded**, in an operand too. Only a type can't read it: that is
   E0347 (generics.constant-arguments).

## Unresolved questions

- **Decided on acceptance:** floats stay out of the first version, because no value argument is a float. They can be
  added without breaking a program.
- **Before implementation:** none.
- **Before release:** the known limitation on value arguments names constants as the way to compute a
  size, and the rationale of value parameters records the reasons above.
