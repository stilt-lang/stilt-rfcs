- Status: accepted
- Number: 0006
- Author: Eyusd
- Edition: none: every edition gets the same tables
- Pull request: none yet
- Tracking issue: none yet

# Unicode versions

## Summary

A release of January may move the tables of `std.text` to a later version of Unicode, for the
packages of every edition, and no other release changes them. The promise that a release keeps
every program's output names this as its one exception. The first such release is 2028.1.0, which
moves the tables from Unicode 17.0.0 to 18.0.0.

## A plain example

```stilt
use std.text

fn main() / io {
  let letter = "\u{277}"
  let capital = text.upper(letter)
  print("{text.unicode_version()} {capital == letter} {capital == "\u{a7dd}"}")
}
```

What it does: with the tables of Unicode 17.0.0 it prints `17.0.0 true false`. `ɷ`, U+0277, has no
capital letter there. Unicode 18.0.0 adds one, U+A7DD, so release 2028.1.0 prints
`18.0.0 false true`.

What goes wrong without the feature: nothing allows that second output. Every release gives a
program the output that the one before it gave
([versions.programs-kept](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.programs-kept)). An edition can't help, since it never changes what
an item of `std` does ([editions.what-an-edition-changes](https://github.com/stilt-lang/stilt/blob/main/reference/04-programs.md#editions.what-an-edition-changes)). And `std.text` states its version,
`"17.0.0"`, which `text.unicode_version()` prints. So the tables stay at 17.0.0 for good, and
`text.is_letter` is false of each of the 13,007 characters that Unicode 18.0.0 adds.

## Motivation

Unicode publishes a version most years, in September. Unicode 18.0.0 is of
[16 September 2026](https://www.unicode.org/versions/Unicode18.0.0/). A program that checks a name, folds a key or splits words on letters meets
the added characters once fonts and keyboards have them.

The toolchain meets the question first. The tables are written from the data of Rust's `char`, and a
test fails when they differ from it (`compiler/stilt-db/tests/unicode_tables.rs`). Rust's main
branch already holds [Unicode 18.0.0](https://github.com/rust-lang/rust/blob/main/library/core/src/unicode/unicode_data.rs). So the first update of the pinned Rust toolchain
that brings it fails the test, and the only fix that the test accepts breaks versions.programs-kept.

How much a new version changes, for the functions of `std.text`, counted from the Unicode Character
Database's files of each version:

| From | To | Characters added | Earlier characters with another result |
| --- | --- | --- | --- |
| 13.0.0 | 14.0.0 | 838 | 0 |
| 14.0.0 | 15.0.0 | 4,489 | 10: 5 become Alphabetic and 5 Lowercase |
| 15.0.0 | 16.0.0 | 5,812 | 35: 33 become Alphabetic and 2 gain a capital |
| 16.0.0 | 17.0.0 | 4,803 | 3: 2 gain a capital, and U+0295 stops being Lowercase |
| 17.0.0 | 18.0.0 | 13,007 | 4 gain a capital: U+0277, U+027C, U+AB4B and U+AB4C |

`text.lower` changed for no earlier character in any of these steps. So nearly every change is to a
character that the earlier version didn't have, and a program sees one only in a text that holds
such a character.

What this is not for: normalization, grapheme clusters, collation or any other data that `std`
doesn't hold.

## The rules

```diff
 <a id="versions.programs-kept"></a>
-Every release of the toolchain accepts every program that the release before it accepted, with the same diagnostics, output and exit status.
+Every release of the toolchain accepts every program that the release before it accepted, with the same diagnostics, output and exit status, but for what a program reads from Unicode's data ([versions.unicode-kept](#versions.unicode-kept)).
```

```diff
+<a id="versions.unicode-kept"></a>
+The tables of `std.text` hold one version of Unicode, the same for the packages of every edition ([std.text](17-std.md#std.text)). Only a release of January may change them, and only to a later version of Unicode. A release of any other month holds the version that the release before it held. A result of a function of `std.text` then changes only for these:
+
+- a text that holds a scalar value that the earlier version left unassigned;
+- a text that holds a scalar value whose data the later version corrects or completes, as Unicode's stability policies allow;
+- `text.unicode_version()`.
+
+The release's notes name both versions and list the scalar values of the second kind. No other rule of the Reference depends on the version of Unicode.
+
+Checked by: a test that compares the tables with those at the tag of the last release, unless `VERSION` names the next release and it is of January (`compiler/stilt-db/tests/unicode_tables.rs`).
```

```diff
 <a id="std.text"></a>
-`text.unicode_version()` is the version of Unicode that the tables hold, `"17.0.0"`.
+`text.unicode_version()` is the version of Unicode that the tables hold, `"18.0.0"`, which a later release may change ([versions.unicode-kept](21-versions.md#versions.unicode-kept)). A scalar value that this version leaves unassigned has no mapping and none of the properties below.
```

The second diff's last sentence holds today. Identifiers are ASCII ([lexical.identifiers](https://github.com/stilt-lang/stilt/blob/main/reference/02-lexical.md#lexical.identifiers)), and so
are the methods of `str` that change case, trim and classify ([std.str-classes](https://github.com/stilt-lang/stilt/blob/main/reference/17-std.md#std.str-classes)) and the
classes `\w`, `\d` and `\s` of `std.regex` ([std.regex-syntax](https://github.com/stilt-lang/stilt/blob/main/reference/17-std.md#std.regex-syntax)). Strings order by their bytes. Widths
count scalar values, and `Show` escapes a fixed list of characters. The form of UTF-8 and the
range of scalar values never change. A rule that comes to depend on Unicode's data has to say so in
versions.unicode-kept.

### Where the tables come from

The tables take their data from the files of the Unicode Character Database for the version they
name: `UnicodeData.txt`, `SpecialCasing.txt`, `DerivedCoreProperties.txt` and `PropList.txt`. They
don't take it from Rust's `char`. The pinned Rust can then move in any month and the tables stay. The
rationale's sentence on their origin, "The tables are written from Rust's `char`", changes with it.
While Rust's version is the same as the tables', the test still compares the two.

### Interactions

- **Inference, effects, modes, facts and `without`.** None. A table's length changes no fact.
- **Editions.** None. A package of 2027 and one of 2028 in one program share the tables, so a key that
  one package makes with `text.lower` is found by the other.
- **Macros.** A procedural macro that calls `std.text` while it runs gets the release's tables, so its
  expansion can differ after January as a run's output can.
- **The interpreter and the compiler** read the same `std/text.lt`, so they move together.

### Tests

- `std.text`: `text/case.lt` prints the version, so its expectation changes in the January release,
  under versions.unicode-kept. A new test holds the four characters above, with the results that
  Unicode 18.0.0's data gives, and one unassigned scalar value.
- Every other conformance test names only characters whose results the later version keeps. The
  release's script checks this from the list of changed characters.
- `versions.unicode-kept`: the toolchain's test above, run on a `VERSION` of January, on one of another
  month, and on tables of an earlier version.

## The error tax

The rule rejects no program, so it adds no code. Its mistakes appear in a test that fails after an
upgrade, and in the toolchain's own release.

**A program's test that states the version.** `stilt test` reports it as it reports any assertion:

```text
main.lt:5: test "the tables" failed
  panic: assert: the assertion is false: "18.0.0" == "17.0.0"
    at main.lt:5:23
```

The fix is to leave the version out of the test. Store `text.unicode_version()` beside data that
depends on it, and rebuild the data when the two differ:

```stilt fragment
if index.version != text.unicode_version() { index = build_index(names) }
```

**A program's test on a character that changed.** The assertion shows both texts, and the release's
notes list the character:

```text
std.text holds Unicode 18.0.0; it held 17.0.0. Results that change for characters
that 17.0.0 had:
  text.upper: U+0277, U+027C, U+AB4B, U+AB4C
```

**A change of the tables in a release of another month.** The toolchain's test stops it:

```text
std/text.lt holds Unicode 18.0.0, and release 2027.3.0 held 17.0.0. Only a January
release changes the tables (versions.unicode-kept): restore them, or wait for 2028.1.0.
```

**A pinned Rust of another version.** It is no error, and the test says what it skipped:

```text
std/text.lt holds Unicode 17.0.0 and Rust's char 18.0.0: checked against the Unicode
Character Database's files alone.
```

## Compatibility

- **Programs.** Every program is still accepted. Its output changes only as the rule says: for 2028.1.0,
  in a text that holds one of the 4 characters above or one of the 13,007 that are added, and where it
  prints the version.
- **Edition.** None. The change reaches packages of every edition, because their values meet in one
  program.
- **`stilt migrate`.** It has nothing to rewrite.
- **A package's API.** No change.
- **A program that must keep one version,** as a protocol that fixes it does, copies `std/text.lt` of
  the release it wants into a package. The file is ordinary Stilt with no natives. Copied into a
  package as its module `text17`, with its first line changed, it checks and runs under
  2027.1.0.

## Alternatives

How other languages treat it:

| Language | What it ships | When it moves | What it promises |
| --- | --- | --- | --- |
| Rust | `char::UNICODE_VERSION`: 16.0.0 in 1.90, 17.0.0 in 1.95 and in 1.99 | In any release | Its [documentation](https://doc.rust-lang.org/std/primitive.char.html#associatedconstant.UNICODE_VERSION) says that the methods and the constant change over time, and that this "is not considered to be a breaking change" |
| Go | `unicode.Version`: 15.0.0 from 1.21 to 1.26, 17.0.0 on its main branch | In any six-monthly release, named in its [notes](https://go.dev/doc/go1.21) | The [Go 1 promise](https://go.dev/doc/go1compat) doesn't mention Unicode |
| Swift | Tables in the standard library, generated from [15](https://github.com/swiftlang/swift/tree/release/6.0/utils/gen-unicode-data/Data) in 6.0, [16](https://github.com/swiftlang/swift/tree/release/6.2/utils/gen-unicode-data/Data) in 6.2 | With a release, and on Apple's systems with the system, which holds the library | No statement found |
| Python | `unicodedata.unidata_version`: 15.0.0 in 3.12, 15.1.0 in 3.13, 16.0.0 in 3.14, 17.0.0 in 3.15 | Once a year, in a feature release | Its [module](https://docs.python.org/3/library/unicodedata.html) also keeps `ucd_3_2_0`, a second set of tables, for a protocol that needs it |

All four move, none ties the move to a language version that a package chooses, and Python's yearly
step is the closest to this RFC.

- **Doing nothing.** The tables stay at 17.0.0, and a test holds back the pinned Rust. Programs that
  need newer data carry their own tables, each of a different version, which is the disagreement
  `std.text` exists to end.
- **Tables for each edition.** An item of `std` would do one thing for one package and another for its
  dependency. A key made by one wouldn't be found by the other. It would also keep every version's
  tables in every program that mixes editions.
- **A module for each version,** as `std.text18`. Programs then choose, and most keep the first one
  they wrote. Each version stays in `std` for good, 32 KB of source each.
- **An update in any release,** as Rust and Go do. New characters arrive a few months sooner. But a test
  that passes in March could fail in April, and formatting already waits for January for that reason
  ([versions.formatting-kept](https://github.com/stilt-lang/stilt/blob/main/reference/21-versions.md#versions.formatting-kept)). Unicode's September leaves four months to January.
- **An update that January must make.** A version of Unicode with a mistake in it, or one that comes
  late, would then hold the release. The rule says "may".
- **`unicode_version` removed.** The one output that changes for every caller would go. Programs that
  store folded keys need it to know when to rebuild them.

What the choice gives up: the word "every" in versions.programs-kept, for one module, once a year.

## Unresolved questions

- **Decided on acceptance:** versions.programs-kept states the exception, as here, so that nobody reads the promise
  without it.
- **Before implementation:** where the database's four files live. They are 3.6 MB for a version, so the
  repository can hold a digest of each and the script that fetches them, or the files compressed.
- **Before release:** the list of changed characters for the notes, from the script that makes the
  tables.
- **Later:** if `std` gains normalization or grapheme clusters, whose data changes for more characters
  in a year, whether one version number covers all the tables.
