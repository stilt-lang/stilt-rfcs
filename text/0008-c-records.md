- Status: accepted
- Number: 0008
- Author: Eyusd
- Edition: 2027, as an additive change
- Pull request: https://github.com/stilt-lang/stilt-rfcs/pull/8
- Tracking issue: none yet

# C records

## Summary

A `c.Ptr<T>` can point at a record. A record whose fields all have types that C holds is a
**C record**, and C holds it as the struct with the same members in the same order. `read`,
`write`, `read_list`, `offset` and the methods that lend a list convert between the Stilt value and
that struct. A record with no fields names a struct that C doesn't show, so `sqlite3 *` and
`sqlite3_stmt *` get types of their own. There is no attribute and no keyword, and how Stilt holds
the record everywhere else doesn't change.

## A plain example

```stilt
use std.c

/// C's `struct tm`, from `<time.h>`.
type Tm = {
  second: i32,
  minute: i32,
  hour: i32,
  day: i32,
  month: i32,
  year: i32,
  weekday: i32,
  yearday: i32,
  dst: i32,
  offset: i64,
  zone: c.Str,
}

extern fn gmtime_r(time: c.Ptr<i64>, tm: c.Ptr<Tm>) -> c.Ptr<Tm>

fn date(seconds: i64) -> str {
  var tm: List<Tm> = [c.zero()]
  let found = tm.with_mut_ptr(|out| [seconds].with_ptr(|time| {
    unsafe because "out has room for one struct tm" { gmtime_r(time, out) }
  }))
  assert !found.is_null()
  "{tm[0].year + 1900}-{tm[0].month + 1}-{tm[0].day}"
}

fn main() / io { print(date(1_700_000_000)) }
```

What it does: it prints `2023-11-14`. C fills the struct, and the program reads its fields by name.

What goes wrong without the feature: today `c.Ptr<Tm>` is E0353, so the program lends a list of
fourteen `i32`s and reads the year as `tm[5]`:

```stilt
extern fn gmtime_r(time: c.Ptr<i64>, tm: c.Ptr<i32>) -> c.Ptr<i32>
  …
  var tm: List<i32> = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
  …
  "{tm[5] + 1900}-{tm[4] + 1}-{tm[3]}"
```

The reader must know that a `struct tm` is 56 bytes with 4 of padding after its ninth member. A list
one element short lets C write past its end. And `offset`, a `long`, is in two halves, at indexes 10
and 11.

## Motivation

Most C libraries take structs by address. These are the functions declared by seven libraries'
headers in the macOS SDK (zlib, sqlite3, curl, libxml2, expat, bzip2 and `<time.h>`), sorted by what
a declaration of each needs:

| What the function needs | Functions |
| --- | ---: |
| Only types that a foreign function takes today | 318 |
| The address of a struct the header doesn't show, `c.Ptr<()>` today | 329 |
| The address of a struct that this RFC makes a C record | 448 |
| A callback | 128 |
| A variable number of arguments | 24 |
| A struct passed or returned by value | 1 |
| The address of a struct with a union or a bit-field | 1 |

Today 647 of these 1,249 functions can be declared, and 329 of those take any address at all. With C
records, 1,095 can be. zlib shows it best: of its 81 functions, 62 take a `z_stream` or a `gzFile`,
so only the one-call functions such as `compress` can be called without counting bytes.

This is the part of "layout control" that changes what a program does. A layout that C reads is an
agreement with code Stilt doesn't compile, so the program must write it. It is written as the
record's fields in the header's order, and it holds only in memory that C reads. How Stilt holds the
same record in a local, a list or a closure stays the compiler's choice.

What it is not for:

- **Packed or over-aligned structs.** See Alternatives.
- **Structs by value, unions, bit-fields and variadic functions.** Each needs a rule per target or a
  kind of type that Stilt doesn't have, and the table says how rarely a header needs the first three.
- **Callbacks.** They are the larger gap, one function in ten, and need rules of their own about
  tasks, panics and effects.
- **Faster Stilt code.** A C record is no faster than any other record.
- **Building on Linux.** A program that links a C library runs and is tested there, and can't be built,
  because a Linux executable is static
  ([c.build-targets](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.build-targets)). C records work there with the C library's own functions, as
  in the example. Lifting that limit is a separate change, and worth at least as much as this one.

## The rules

One new paragraph defines the term, in the chapter's section on calling C:

```diff
+<a id="c.records"></a>
+A **C record** is a declared record type ([declarations.records](10-declarations.md#declarations.records))
+with one or more fields and no generics, whose fields all have types that C holds. C holds these:
+
+- the types of [c.exported-signatures](#c.exported-signatures) other than `()`;
+- `c.Ptr<T>`, for a `T` that [c.types-c-takes](#c.types-c-takes) allows, and `c.Str`;
+- `Array<T, n>` ([generics.arrays](07-types.md#generics.arrays)) of a type that C holds, with `n`
+  at least 1;
+- another C record.
+
+C holds a C record as a struct whose members are its fields in their order, and an `Array<T, n>` as
+an array of `n` members. The alignment of a number, a `bool` or an address is its size, an array's is
+its element's, and a record's is the greatest of its fields'. Each field stands at the first multiple
+of its alignment after the field before it, and a record's size is a multiple of its alignment. The
+bytes between fields are written as 0, and never read. This says what C reads and writes at an
+address, and nothing about how a program holds the record elsewhere.
+
+A record with no fields and no generics is a **handle type**. It stands in a `c.Ptr` for a struct
+whose members C doesn't show, as `type Database = {}` for `sqlite3`.
```

```diff
 <a id="c.types-c-takes"></a>
 A foreign function's parameters and result have the types of
 [c.exported-signatures](#c.exported-signatures), or one of three more:
 
 - `c.Ptr<T>`, from the module `std.c` ([c.module-std-c](#c.module-std-c)), an address that C reads or
-  writes, for `T` one of those types, `()` for `void`, or another `c.Ptr`;
+  writes, for `T` one of those types, `()` for `void`, `c.Str`, another `c.Ptr`, a C record or a
+  handle type ([c.records](#c.records));
 - `c.Str`, from `std.c`, a NUL-terminated string, C's `const char *`;
 - `()`, as a result only.
 
-Any other type is E0353, *type C can't take*, at the type.
+Any other type is E0353, *type C can't take*, at the type. A record by itself is one, since C takes a
+record's address and not the record. When a record in a `c.Ptr` isn't a C record because of a field,
+the message names the first such field and its type.
```

```diff
 <a id="c.element-types"></a>
 `read`, `write`, `read_list` and `offset` take a `c.Ptr<T>` whose `T` is a type of
-[c.exported-signatures](#c.exported-signatures) other than `()`, or a `c.Ptr`. They read and write
-each `T` as C holds it. An integer or a float is held in its width, `bool` in one byte, 0 or 1, and a
-`c.Ptr` in the width of the target's addresses. With any other `T`, a type parameter among them, the
-call is E0353, at the call.
+[c.exported-signatures](#c.exported-signatures) other than `()`, a `c.Ptr`, a `c.Str` or a C record
+([c.records](#c.records)). They read and write each `T` as C holds it. An integer or a float is held
+in its width, `bool` in one byte, 0 or 1, and a `c.Ptr` or a `c.Str` in the width of the target's
+addresses. With any other `T`, a type parameter or a handle type among them, the call is E0353, at
+the call.
```

```diff
 <a id="c.module-std-c"></a>
 …
 - `c.null()`, a `c.Ptr<T>` whose address is 0, its `T` inferred;
+- `c.zero()`, the `T` that C holds as bytes that are all 0, its `T` inferred: 0 for a number, `false`,
+  the address 0, and a record or an array of these. `T` is a type that `read` takes
+  ([c.element-types](#c.element-types)), or the call is E0353, at the call;
 …
```

`c.zero` is needed because a `c.Str` has no literal, so without it a record that holds one can't be
made before C fills it.

```diff
 <a id="c.lending-buffer"></a>
 …
 - `xs.with_ptr(f)` calls `f` with the address of the list's first element, a `c.Ptr<T>`, and returns
   what `f` returns. The list stays alive and unmoved until `f` returns. An empty list lends an
   address that isn't 0 and that C may not read.
 …
+
+A list of C records is lent as a copy: the address is that of its elements as C holds them, one after
+another, and it stays the same until `f` returns. When `f` returns, `with_mut_ptr` reads the copy back
+into the list.
```

```diff
 <a id="c.lending-methods"></a>
 … `with_mut_ptr` allocates, as a native whose `inout` parameter names `List` does
-([facts.native-allocation](15-facts.md#facts.native-allocation)). `with_ptr` does neither.
+([facts.native-allocation](15-facts.md#facts.native-allocation)). `with_ptr` doesn't panic, and
+allocates only for a list of C records ([c.lending-buffer](#c.lending-buffer)).
```

```diff
 <a id="facts.native-allocation"></a>
 …
-- of `List<T>`: `len`, `is_empty`, `get` and `with_ptr`; of `Map<K, V>`: …
+- of `List<T>`: `len`, `is_empty`, `get`, and `with_ptr` of a list whose elements aren't C records
+  ([c.records](20-builds.md#c.records)); of `Map<K, V>`: …
 …
-- of `std.c`: `null`, the `is_null`, `offset`, `address`, `read` and `write` of `Ptr<T>`, and
-  `Str.is_null`;
+- of `std.c`: `null`, `zero`, the `is_null`, `offset`, `address`, `read` and `write` of `Ptr<T>`, and
+  `Str.is_null`;
```

The fact is decided at each call, because a call of `with_ptr` with a type parameter as `T` is E0353.

What doesn't change:

- **Inference.** `T` of a `c.Ptr<T>` is inferred as today. No type becomes a C record by being used as
  one: the record's declaration decides it.
- **Effects and `unsafe`.** `read` and `write` of a C record are unsafe, as of a number
  ([c.unsafe-operations](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.unsafe-operations)). `c.zero` is safe.
- **Recursion.** A record may hold a `c.Ptr` to its own type, as a C list's node does. The compiler
  accepts such a declaration today, and so does the interpreter, since a `c.Ptr` is an address and
  not the record.
- **Grammar, trees and `stilt fmt`.** No change.
- **Compile time.** A macro's run stops at `c.zero` as it does at `c.null`
  ([c.calls](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.calls)).
- **Exported functions.** They take no `c.Ptr`, so no C record appears in a generated header.

The layout rule is written out, and not left to "the target's C ABI", so that both implementations
compute it the same way. It was compared with the offsets, sizes and alignments that clang gives seven
structs, nested ones and arrays among them, on each of the four targets. All 216 agree.

Conformance tests, all under `foreign/` and run by both implementations:

- `foreign/record_out.lt` (c.records, c.lending-buffer): the example above, and the same through
  `p.read()`.
- `foreign/record_layout.lt` (c.records): `offset(1)` and byte reads of a lent copy, for a record that
  mixes widths, holds an `Array` and holds another record. The expected bytes come from the rule.
- `foreign/record_padding.lt` (c.records): the bytes between fields are 0 after a `write`.
- `foreign/record_lists.lt` (c.lending-buffer): two records lent, changed through `offset` and
  `write`, and read back; an empty list.
- `foreign/handle_types.lt` (c.records): two handle types, one passed for the other, which is E0311.
- `foreign/zlib_stream/` (c.records, c.types-c-takes): a `z_stream` that deflates a list and inflates
  it again, within one call of `with_mut_ptr`, since zlib checks that the stream hasn't moved.
- `foreign/record_fields.lt` (c.types-c-takes, c.element-types): E0353 for a record with a `str`, with
  a list, with a type parameter, by value, and with an `Array` of size 0; for `read`, `offset` and
  `with_ptr` of a handle type.
- `foreign/record_facts.lt` (c.lending-methods, facts.native-allocation): `with_ptr` under
  `without alloc`, accepted for a list of `u8` and E0204 for a list of C records.

## The error tax

Every mistake below is E0353 or an existing code, so there is no new one.

**A field that C can't hold.**

```text
── TYPE C CAN'T TAKE ───────────────────────────────────── main.lt:5:27  [E0353]

C can't hold a `User`, because its field `name` is a `str`:

  3 │ type User = { id: u32, name: str }
    │                              ─── a `str`
   …
  5 │ extern fn user_load(user: c.Ptr<User>) -> i32
    │                           ^^^^^^^^^^^

C holds numbers, `bool`, `c.Ptr`, `c.Str`, arrays and records of these. For a
`char *` member write `c.Str`, and for a `char name[32]` member write
`array.Array<u8, 32>`.
```

**The record itself, where C takes its address.**

```text
── TYPE C CAN'T TAKE ───────────────────────────────────── main.lt:5:22  [E0353]

C takes a record's address, not the record:

  5 │ extern fn mktime(tm: Tm) -> i64
    │                      ^^

To fix it, take the address:

  5 │ extern fn mktime(tm: c.Ptr<Tm>) -> i64
    │                      ++++++  +
```

When the C function does take the struct by value, the help says instead to write a C function that
takes its address and to link it.

**Reading through a handle.**

```text
── TYPE C CAN'T TAKE ──────────────────────────────────── main.lt:12:33  [E0353]

`Database` has no fields, so nothing can be read from its address:

  12 │   unsafe because "db is open" { db.read() }
     │                                 ^^^^^^^^^

A record with no fields stands for a struct that C doesn't show. Pass its address
to the C library's functions, or declare the fields that the header gives.
```

**An allocation where none is allowed.**

```text
── FACT BEYOND A `without` LIMIT ────────────────────────── main.lt:9:3  [E0204]

`List.with_ptr` allocates a copy of these `Point`s as C holds them, but `draw`
says `without alloc`:

  8 │ fn draw(points: List<Point>) without alloc {
    │                                      ───── the limit
  9 │   points.with_ptr(|p| submit(p))
    │   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

A list of numbers is lent without a copy. Hold the points as a list of `f32`, or
let the caller lend them.
```

**The mistake no message catches.** Two fields in the wrong order, or an `i32` where the header says
`long`, is a C record like any other, and C reads the wrong bytes. That is why `read`, `write` and the
call are `unsafe`. Writing the declarations from the header removes the mistake at its source, which is
the subject of a companion RFC.

## Compatibility

- Additive, edition 2027. Every program that is accepted today means the same. Programs that become
  accepted were E0353.
- `stilt migrate` has nothing to do.
- API: a `pub` record's fields, and their order, become what a C library reads when some code points a
  `c.Ptr` at the record. The order of a record's fields isn't part of a package's API today
  ([versions.api](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.api)), and stays out of it: the header decides the order, so
  a change of it is a repair.
- `std` gains `c.zero`.
- The rationale of the chapter says that structs were left out because each needs layout rules that
  the bridge avoids. That sentence changes: this is the one layout rule, for memory that C reads.

## Alternatives

- **An attribute that sets the layout of a type, as `#[repr(C)]` in Rust or `extern struct` in Zig.**
  The attribute changes how the value is held everywhere, which is a strategy, and it is one more thing
  to forget. What this RFC gives up by not having it is lending a list of records without a copy.
- **Lay out every list of C records as C holds it.** Then `with_ptr` would need no copy. It is the
  compiler's to choose, and it would slow programs that never call C if their records are narrow and
  are read more than they are stored. If a benchmark shows that the copy matters, the lists can change
  and `with_ptr` can lose its `alloc`, which breaks no program.
- **`packed` and `aligned`.** A packed struct is read with `offset` on a `c.Ptr<u8>`, a few lines for a
  case that none of the seven headers has. Alignment beyond C's own is a request about speed, or a
  requirement of a device, which is code for a C file.
- **Views of C memory, with a type per layout.** A `c.Ptr<Tm>` could read one field without the rest,
  as `p.year`. It is a convenience over `p.read().year`, whose unused loads the C compiler can drop.
- **`c.out(|p| …)`, which makes the record, lends it and returns it.** Shorter than a list of one, but
  the list of one is how a program lends a number today.
- **Leave handle types out.** `c.Ptr<()>` works for all of them, and lets a statement be closed as a
  database with no error. A record with no fields has no other meaning here, so the rule costs one
  sentence.
- **Do nothing.** Programs keep counting bytes, or keep a C file of accessors beside each library.

## Settled while it was built

The Reference has these rules. Where they differ from the text above, they replace it.

1. **A record that holds itself through an array isn't a C record.** `type Two = { more: Array<Two, 2> }` is a type
   that Stilt accepts, since declarations.recursive-types stops at a collection. Its size as a struct would have no end.
   It is E0353, at the field.
2. **A type of 2^63 bytes or more isn't one that C holds**, with addresses counted as 8 bytes wide, so that a program has
   the same errors for every target.
3. **Any byte other than 0 is `true` for a `bool`.** C may set one to a value other than 0 and 1, and the first
   implementation then had a `bool` that was neither `true` nor `false`.
4. **`c.Ptr<T>`, for every `T`, and `c.Str` implement `Eq`, `Ord`, `Hash` and `Show` by their address.** So `==` on two
   `c.Str`s compares where the strings are, and `a.to_str() == b.to_str()` compares their texts. Version 2027.1.0
   accepted these comparisons, and most of them crashed.
5. **A list lent with `with_mut_ptr` holds what C wrote also when the function raises**, or when a handler ends the
   call, as every `inout` argument does.
6. **Lending a list of `c.Ptr` or `c.Str` has no `alloc`**, on any target. On WebAssembly, whose addresses are 4 bytes
   wide, the call makes a copy, which facts.allocation names as the one allocation that isn't counted. Version 2027.1.0
   accepts such a call under `without alloc`, so counting it would refuse a program. A list that held its addresses in
   the target's width would need no copy, and no program could tell the difference.
7. **A `c.Ptr<T>` doesn't make a type recursive**, so reading a node of a C list doesn't allocate.
8. **An `Array` directly in a foreign function's `c.Ptr` stays E0353.** C takes the address of its first element, a
   `c.Ptr` to the element's type.
9. **Both back ends convert a record through one function of the runtime**, which reads a description of the layout that
   the compiler writes as static data. It holds each offset for addresses of 8 bytes and of 4.

## Unresolved questions

- Decided on acceptance: a struct whose members differ between targets stays the program's concern. `long` is `i64` on
  three targets and `i32` on `wasm32-wasip1`, and Linux's `struct stat` differs between x86-64 and aarch64. A foreign
  function has the same limit today with `long` in its signature, and a way to choose a declaration by target would be an
  RFC of its own.
- Before release: the cost of the copy when a list of a million records is lent, stated in the documentation of
  `with_ptr`. A first measurement gives 13 to 14 ms for a million records of 16 bytes with `with_ptr`, and about 35 ms
  with `with_mut_ptr`, in a release build on a busy machine.
