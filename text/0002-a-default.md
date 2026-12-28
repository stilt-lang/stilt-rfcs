- Status: stable, in 2027.1.1
- Number: 0002
- Author: Eyusd
- Edition: 2027, as an additive change
- Pull request: none yet
- Tracking issue: none yet

# A default: a seventh rule of acceptance

## Summary

`m[k]` reads a map's default for a missing key, so it can't panic when the map was made by
`Map.with_default`. A seventh rule of acceptance, the **default**, proves such an access when the
body itself made the map with `Map.with_default` and never replaced it. The counting idiom then
passes `without panic` with no new type and no rewrite.

## A plain example

```stilt
module words
  without panic

pub fn frequencies(words: List<str>) -> Map<str, i64> {
  var counts = Map.with_default(0)
  for w in words { counts[w] += 1 }
  counts
}
```

What it does: it counts each word. `stilt show words.frequencies` prints
`proved missing-key by a default` at line 6, where today it prints `panic`.

What goes wrong without the feature: today line 6 is E0204. Whether a map has a default is known
only at run time ([std.maps](https://github.com/stilt-lang/stilt/blob/main/reference/17-std.md)),
so the read inside `+=` counts as a possible `missing-key` panic, although it never panics. The
user rewrites the idiom to fit the key rule:

```stilt
  var counts = Map.new()
  for w in words {
    if !counts.contains(w) { counts[w] = 0 }
    counts[w] += 1
  }
```

That's two lines more and a second hash of each word, and it drops the feature that
`with_default` exists for. Or the user writes `counts[w] = counts.get_or(w, 0) + 1`, which hashes
twice too.

## Motivation

`Map.with_default` exists for counting, grouping and summing: word counts, histograms, adjacency
lists, totals per key. Each of these is a loop of `m[k] += v` or `m[k].push(x)`. Modules that
promise `without panic` are those whose authors care most, and today they can't use it. The rule
is a shape of code that a reader sees in one body, as the other six are, so it keeps
[facts.rules-of-acceptance](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.rules-of-acceptance)'s promise that what is
accepted never depends on the analysis.

It is not a way to track defaults across functions. A map received as a parameter, read from a
field or returned by a call isn't covered: a signature doesn't say whether its map has a
default, and this RFC doesn't make it say so. Those cases keep `get_or`.

## The rules

```diff
 <a id="facts.rules-of-acceptance"></a>
-There are six **rules of acceptance**:
+There are seven **rules of acceptance**:
 …
 - the **key** ([facts.keys](#facts.keys));
+- the **default** ([facts.defaults](#facts.defaults));
 - the **counting loop** ([facts.counting-loops](#facts.counting-loops));
```

```diff
+<a id="facts.defaults"></a>
+An access `m[k]` of a map, other than the store of `m[k] = v`, is proved when all of these hold:
+
+- `m` is the name of a binding that the body declares, whose declaration gives it a call
+  `Map.with_default(d)`;
+- nothing in the body assigns `m` again, and nothing passes it `inout` but as the receiver of a
+  method of `Map`.
+
+The methods of `Map` keep a map's default ([std.maps](17-std.md#std.maps)), and only an
+assignment or a function of the program's own can replace the map. So
+`var counts = Map.with_default(0)` followed by `counts[w] += 1` anywhere in the body is proved,
+while a parameter, a field or the result of a call never is.
```

```diff
 <a id="facts.closest-rule"></a>
 …
 - the key, for a map's key;
+- the default, instead of the key, for a map whose binding the body declares with a call of
+  `Map.with_default`;
 …
+- **Default:** `a default needs nothing to assign counts, which line 4 does`, or `… to pass
+  counts inout, which line 4 does`.
```

The rule reads only the body's text, as the others do. It changes no fact's meaning, no
inference, no type, and nothing in `std`. `stilt show` prints `proved missing-key by a default`
([facts.shown-proofs](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.shown-proofs)), and release builds drop the check, as they do for any
proved check.

Conformance tests:

- `verification/defaults.lt`: the counting loop, `m[k].push(x)` through a list default, a read
  after `clear()` and `retain`, all under `without panic`, with their output.
- `verification/defaults_rejected.lt`: a reassignment of the map, an `inout` pass to a function
  of the program, a parameter that holds a map with a default, and `Map.new()`, each E0204 with
  the closest rule's message.

## The error tax

**The map is replaced.**

```text
── FACT BEYOND A `without` LIMIT ─────────────────────── main.lt:7:5  [E0204]

This read of `counts[w]` can panic, but the module's header says `without panic`:

  7 │     counts[w] += 1
    │     ^^^^^^^^^

A default needs nothing to assign counts, which line 5 does.
```

**The map comes from a parameter.**

```text
── FACT BEYOND A `without` LIMIT ─────────────────────── main.lt:3:3  [E0204]

This read of `totals[k]` can panic, but `add` says `without panic`:

  3 │   totals[k] += v
    │   ^^^^^^^^^

A key needs a test that gives totals.contains(k), or a store of k before it.
Read it through `get_or(k, 0)`, which can't panic.
```

**The map is passed to a function of the program.**

```text
── FACT BEYOND A `without` LIMIT ─────────────────────── main.lt:8:5  [E0204]

This read of `counts[w]` can panic, but the module's header says `without panic`:

  8 │     counts[w] += 1
    │     ^^^^^^^^^

A default needs nothing to pass counts inout, which line 6 does.
```

No new code: each is E0204, and the default joins the closest-rule messages.

## Compatibility

- **Accepts more programs and rejects none.** A program that passes today still does, and its
  meaning doesn't change: a proved check can't fail, so a debug build, which keeps it, behaves as
  a release build does, which drops it.
- **Edition 2027,** additive. Nothing to migrate.
- **API.** None. What verification proves is no part of a package's API
  ([versions.facts-without-proofs](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.facts-without-proofs)).

## Alternatives

- **A separate type, `DefaultMap<K, V>` or `TotalMap<K, V>`,** whose `[]` never panics. It
  covers parameters and fields too, but it adds a second map to learn, a conversion at each
  boundary, and two of every `Map` function. It would also make a map's default part of its
  type, where today it is a value.
- **Track defaults in the analysis.** That proves more, but [facts.rules-of-acceptance](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.rules-of-acceptance)
  forbids an acceptance that depends on the analysis, so that what is accepted never changes with
  a body's size.
- **Do nothing.** `get_or` already works, at the price of the idiom.

What the winner gives up: the default is known only in the body that made the map.

## Unresolved questions

- Before acceptance: whether `let m = Map.with_default(d)` followed only by reads deserves the
  rule, or whether only `var` should count. The draft takes both, since both are one shape.
