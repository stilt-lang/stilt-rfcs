- Status: accepted
- Number: 0009
- Author: Eyusd
- Edition: 2027, as an additive change
- Pull request: none yet
- Tracking issue: none yet

# Declarations from a C header

## Summary

`stilt new PATH --header FILE` starts a package whose module declares what a C header declares: its
functions as foreign functions, its structs as C records, its integer constants as constants. The
package is source like any other. It is read, committed and checked with no header and no C compiler.
A foreign function's declaration can also give its C symbol, as `= "SDL_Init"`, since a Stilt function
is named in lower case and many C functions aren't.

This RFC depends on the one for C records.

## A plain example

```console
$ stilt new zlib --header zlib.h --link z
$ stilt check zlib
```

`zlib/src/main.lt` then holds, among the rest:

```stilt
// The declarations of <zlib.h> for aarch64-macos, written by `stilt new`.

use std.c

pub const Z_OK: i32 = 0
pub const Z_BUF_ERROR: i32 = -5

/// C's `z_stream`.
pub type ZStream = {
  next_in: c.Ptr<u8>,
  avail_in: u32,
  total_in: u64,
  …
}

pub extern fn compress(dest: c.Ptr<u8>, dest_len: c.Ptr<u64>, source: c.Ptr<u8>, source_len: u64) -> i32
pub extern fn deflate(strm: c.Ptr<ZStream>, flush: i32) -> i32

// Left out:
// - `gzprintf` takes a variable number of arguments.
// - `inflateBack` takes a callback.
```

A program that depends on the package writes the safe wrapper, which is where someone who has read
zlib's manual says why the call is right:

```stilt
use zlib

/// `data` deflated, or `None` when zlib refuses it.
fn deflated(data: List<u8>) -> Option<List<u8>> {
  let size = data.len().wrap_to_u64()
  var out: List<u8> = List.repeat(0, data.len() + data.len() / 1000 + 64)
  let (status, len) = out.with_mut_ptr(|dest| {
    var room = [size + size / 1000 + 64]
    let status = room.with_mut_ptr(|r| data.with_ptr(|source| {
      unsafe because "dest has room for the bytes that r counts" { zlib.compress(dest, r, source, size) }
    }))
    (status, room[0])
  })
  if status == zlib.Z_OK { Some(out.slice(0, len.wrap_to_i64())) } else { None }
}
```

What goes wrong without the feature: someone types 81 declarations from `zlib.h`, or 291 from
`sqlite3.h`. A `u32` where the header says `uLong` compiles, runs, and reads the wrong register or the
wrong bytes. Nothing in Stilt can notice.

For the other half, take a header whose functions are capitalized:

```stilt
extern fn SDL_Init(flags: u32) -> i32
```

Today this is E0100, and the fix that the compiler prints renames the function to `s_d_l__init`. With
that fix the program is accepted, and ends at the call with `fatal: no C function s_d_l__init`. No
spelling of the declaration works, so no function of SDL can be called without a C file that renames
it. With this RFC it is `extern fn sdl_init(flags: u32) -> i32 = "SDL_Init"`.

## Motivation

The first thing someone does with a C library is declare it. The declarations are mechanical, long,
and wrong in ways that only show at run time. They are also the part of a binding that a person
doesn't need to think about, unlike its wrappers.

The design documents say that C headers are imported directly, as in Zig, with safe wrappers generated
where annotations allow. This RFC proposes the smallest form of that promise and declines the rest:

- **An import that reads the header at each check is declined.** The check would then depend on the
  headers of the machine it runs on. A package has no build script
  ([packages.no-build-time-code](https://github.com/stilt-lang/stilt/blob/main/reference/04-programs.md#packages.no-build-time-code)), a package's content hash covers all that
  building it reads ([packages.content-hash](https://github.com/stilt-lang/stilt/blob/main/reference/04-programs.md#packages.content-hash)), and the reference interpreter would need a
  C preprocessor and parser. Zig had such an import as a builtin of the language, and deprecated it in
  0.16 in favour of a step of the build ([release notes](https://ziglang.org/download/0.16.0/release-notes.html)).
- **Generated safe wrappers are declined.** A header doesn't say who frees a result, how long an address
  is kept, or which integer is another argument's length. A guess would be an `unsafe` block whose reason
  nobody wrote.

How often capitals matter: every function of expat and of bzip2 is capitalized (`XML_ParserCreate`,
`BZ2_bzCompress`), as are SDL's, Xlib's, Python's and Core Foundation's.

What it is not for: C++ headers, inline functions, macros that take arguments, and callbacks. Each is
left out by name.

## The rules

### A foreign function's symbol

In the grammar ([Syntax](https://github.com/stilt-lang/stilt/blob/main/reference/03-syntax.md)):

```diff
 item            = …
-                | [ DOC ] [ "pub" ] "extern" fn_head [ limits ]
+                | [ DOC ] [ "pub" ] "extern" fn_head [ limits ] [ "=" STRING ]
```

```diff
 <a id="syntax.extern-functions"></a>
-… A foreign function ends at its signature, or at a `without` clause after it, which says what its C
-code doesn't do ([c.effects](20-builds.md#c.effects)). A `where` clause or `= ?` after its signature
-is a syntax error, …
+… After a foreign function's signature may come a `without` clause, which says what its C code doesn't
+do ([c.effects](20-builds.md#c.effects)), and then `=` and a string, its C symbol
+([c.foreign-symbols](20-builds.md#c.foreign-symbols)). A `where` clause or `= ?` after its signature is
+a syntax error, …
```

```diff
-| A foreign function | `(extern FN)`, and `(pub (extern FN))` with `pub`, where `FN` has no `BODY` |
+| A foreign function | `(extern FN)`, and `(pub (extern FN))` with `pub`, where `FN` has no `BODY`; with a symbol, `(extern "SYMBOL" FN)` |
```

```diff
 <a id="c.foreign-functions"></a>
-… with an optional row `/ io`, and its name is its C symbol. Its head ends the item, or a `without`
-clause after it does ([c.effects](#c.effects)), so …
+… with an optional row `/ io`. Its head ends the item, or a `without` clause ([c.effects](#c.effects))
+or a symbol ([c.foreign-symbols](#c.foreign-symbols)) after it does, so …
```

```diff
+<a id="c.foreign-symbols"></a>
+A foreign function's C symbol is its name, or the string after `=`, as in
+`extern fn sdl_init(flags: u32) -> i32 = "SDL_Init"`. The string is a C identifier: one or more ASCII
+letters, digits and `_`, the first not a digit. Any other is E0354, *not a C function's name*, at the
+string. Where a paragraph says that a foreign function is found by its name, or prints that name in
+`fatal: no C function NAME`, the name is its symbol. In a program, the function is called by its
+Stilt name.
```

[c.finding-functions](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.finding-functions) and the E0226 reason of
[c.calls](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.calls) keep their words. The symbol isn't part of a package's API, since a
dependent calls the function by its Stilt name.

### A package from a header

```diff
+<a id="c.package-from-header"></a>
+`stilt new PATH --header FILE` writes a library package whose one module declares what the C header
+`FILE` and the headers of its directory and the directories below it declare. `FILE` is a path, or a
+name that is looked up as `#include <FILE>` does in the host's C include directories. Each `--link NAME`
+adds a name to the manifest's `link` ([c.linking](#c.linking)). The declarations are the host's: a `long`
+is the integer of that width there, and the module's first line names the header and the target. In the
+header's order, the module holds these:
+
+- a foreign function for each function that a declaration can give ([c.types-c-takes](#c.types-c-takes)),
+  with the header's names for its parameters, and with a symbol ([c.foreign-symbols](#c.foreign-symbols))
+  when its Stilt name differs. Its Stilt name is the C name in snake case. A run of capitals is one word,
+  without its last when a lower-case letter follows it, so `XML_ParserCreate` is `xml_parser_create` and
+  `XOpenDisplay` is `x_open_display`;
+- a C record for each struct that one of those functions reaches and that is one ([c.records](#c.records)),
+  and a handle type for each other struct that one reaches. A member that is a function's address is a
+  `c.Ptr<()>`. The type's name is its `typedef`'s, or else its tag, in camel case;
+- a constant for each enumeration constant, and for each macro without parameters whose value is an
+  integer constant expression. Its type is the enumeration's or the expression's, and its name is in
+  capitals.
+
+Each declaration has the doc comment that the header gives it. A name that is a keyword of Stilt, or
+that an earlier declaration took, ends with `_`. A last comment names each function that the module
+leaves out, with the reason. The package holds no `unsafe` block, so a dependent grants it nothing. The
+same header and the same `stilt` give the same bytes.
+
+The header is read by the clang of release builds ([builds.finding-clang](#builds.finding-clang)),
+which the command fetches as a release build does. A header that isn't found, or that clang rejects, is
+an error that gives clang's first message, and no directory is written.
+
+Checked by: the toolchain's tests of new packages.
```

[c.unsafe-in-api](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.unsafe-in-api) and
[c.granting-unsafe](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.granting-unsafe) count `unsafe` blocks, and don't change: the package that
wraps the calls is the one that its users grant `unsafe`.

When the C library changes, the command run into another directory writes the new declarations, and
`stilt diff` between the two directories prints what changed in the API. There's no command to update a
package in place, because an edit made by hand would be lost.

What was tried: the clang that `stilt` pins prints a header's syntax tree as JSON. It read seven headers
of the macOS SDK that way. Its archive holds no header of its own, so `stddef.h` and `stdarg.h` had to
be given to it, a dozen lines that `stilt` would carry. The trees are 0.4 to 2.2 MB for `<time.h>`,
`sqlite3.h` and `zlib.h`. The hand-written version of the package above, with `compress`, runs today
under both implementations.

Conformance tests:

- `foreign/symbols.lt` (c.foreign-symbols, syntax.extern-functions): `extern fn length(s: c.Str) -> u64 =
  "strlen"`, called; the same with a `without` clause before the symbol.
- `foreign/symbol_missing.lt` (c.foreign-symbols, c.finding-functions): the `fatal:` line prints the
  symbol.
- `foreign/symbol_errors.lt` (c.foreign-symbols): E0354 for `""`, `"2d"` and `"a-b"`, and E0100 for an
  interpolated string and for a symbol before the `without` clause.
- `foreign/symbol_on_body.lt` (syntax.extern-functions): E0100 for a symbol on an exported function.
- The toolchain's tests (`compiler/stilt-cli/tests/new.rs`): a header written for the test, with one
  function, struct, enumeration and macro of each kind above, against the module it gives, whose
  expected text comes from the paragraph; the same with two targets' `long`; a missing header; a header
  with an error; and `zlib.h` from a copy in the tests, whose package `stilt check` accepts.

## The error tax

**A capitalized name.** Today's fix gives a program that fails at run time. The fix becomes the one that
works:

```text
── SYNTAX ERROR ────────────────────────────────────────── main.lt:1:11  [E0100]

Stilt names a function in lower case, and `SDL_Init` is a C symbol:

  1 │ extern fn SDL_Init(flags: u32) -> i32
    │           ^^^^^^^^

A foreign function takes a Stilt name, and gives its C symbol after `=`.

To fix it, name it `sdl_init` and keep the symbol:

  1 │ extern fn sdl_init(flags: u32) -> i32 = "SDL_Init"
    │           ~~~~~~~~                   +++++++++++++
```

**A symbol that C can't have.**

```text
── NOT A C FUNCTION'S NAME ─────────────────────────────── main.lt:1:41  [E0354]

`sdl-init` isn't a name that a C function can have:

  1 │ extern fn sdl_init(flags: u32) -> i32 = "sdl-init"
    │                                         ^^^^^^^^^^

A C name holds letters, digits and `_`, and doesn't start with a digit. Copy it
from the header. The library that holds it goes in `link`, in `stilt.toml`.
```

**A header that isn't there.**

```text
error: no header `sqlite4.h` in the C include directories of this machine
  looked in /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include
  Give its path: `stilt new sqlite --header path/to/sqlite4.h`
```

**A header that needs another one first.**

```text
error: `png.h` isn't C that clang accepts:
  pngconf.h:52:10: fatal error: 'zconf.h' file not found
  Nothing was written to `png`.
```

**A function that was left out.** Calling it is E0211, *unknown name*, as for any other. The comment at
the end of the module answers the question, and a search for the name finds it:

```stilt
// Left out:
// - `sqlite3_exec` takes a callback.
```

## Compatibility

- Additive, edition 2027. `= "…"` after a foreign function is E0100 today. No keyword is added.
- `stilt parse --sexp` prints a new form only for the new syntax. The published grammars gain the
  optional symbol.
- `stilt new` gains two flags, and does what it did without them.
- `stilt migrate` has nothing to do.
- API: a symbol isn't part of it. A generated package's version is its author's to choose, as any
  other's.
- The design documents' line about importing headers directly changes to say this.

## Alternatives

- **A command of its own, `stilt bind`.** The name is clearer, and it is one more command for something
  done once for each library. What it makes is a package, which is what `stilt new` makes.
- **A program outside the toolchain.** It could be written in Stilt, and would keep `stilt` smaller. It
  would need its users to have clang, and only `stilt` fetches one. If the reader of headers grows past
  what this RFC lists, it should move out.
- **A procedural macro that takes the header as a file.** A macro may read a file of its package
  ([macros.named-files](https://github.com/stilt-lang/stilt/blob/main/reference/16-meta.md#macros.named-files)), so the header would be committed. The macro would need a
  C preprocessor and parser written in Stilt, and would run them at every check. The declarations would
  not be in the source, where a reader looks for them.
- **An attribute for the symbol, as `#[link_name]` in Rust.** Stilt has no attributes. A string after `=`
  is where a function's definition stands, and this one's definition is in C.
- **Allow capitals in foreign functions' names.** No new syntax. But a capitalized name in Stilt is a type,
  a variant or a constant, and a reader of `SDL_Init(0)` would take it for a variant with a payload.
- **Do nothing about headers and add only the symbol.** That half is worth having alone: it is small, and
  without it some libraries can't be called at all.

## Settled while it was built

The first half, a foreign function's C symbol, is implemented. The Reference has these rules in c.foreign-symbols. Where
they differ from the text above, they replace it.

1. **E0354 is titled *wrong C symbol***, since it is also the error of two declarations of one symbol whose types
   disagree.
2. **Declarations are compared within a package, and only when a string gives the symbol in one of them.** All of the
   package's declarations of that symbol must then agree with the first, those without a string too, so whether there is
   an error doesn't depend on the order of the modules. Version 2027.1.0 accepts two plain declarations of one name with
   different types, so refusing those would refuse a program (versions.programs-kept). Two packages aren't compared,
   since a program that depends on both could change neither.
3. **Two declarations agree when C passes the same**: the same number types in the same places, `bool` for `bool`, an
   address for an address whatever it points at, `()` for `()`.
4. **A symbol can't begin with `stilt_`**, as the runtime's own functions do. A function whose own name begins so stays
   accepted, for the reason of 2.
5. **A symbol may be that of a function that the runtime calls too**, such as `malloc`. Both call the C library's.
6. **The fix for `extern fn SDL_Init(…)`** renames the function to `sdl_init` and adds `= "SDL_Init"`.

The second half, `stilt new --header`, is implemented. The Reference has its rules in c.package-from-header,
c.header-files, c.header-declarations and c.header-names. Where they differ from the text above, they replace it.

1. **`FILE` counts alone when its directory is one that `#include <FILE>` searches**, `/usr/include` among them, since
   such a directory holds many libraries' headers. Links are followed first, so a header that Homebrew links into
   its shared directory counts with those of its own library.
2. **A header that declares no function, variable or type stands for the headers it includes itself.** macOS's
   `time.h` and `stdio.h` only include `_time.h` and `_stdio.h`, so without this rule their packages would be empty.
3. **There is no `-D` and no `-I`.** `FILE` can be a header of the author's own that defines the macros, includes what
   the library's header needs before it, and then includes the library's. By rule 2 it stands for that one. The C
   standard's headers don't count there, unless it includes no other.
4. **A word starts at the last capital of a run only when the small letter after it isn't followed by a digit.** So
   `getIPv6` is `get_ipv6` and `SSLv23_method` is `sslv23_method`. A name with no small letter is divided at `_` alone.
5. **Every name that a module can't give ends with `_`**: not only keywords and names taken earlier, but primitive
   types, the prelude's names, the modules that the package imports, and a parameter named `escaping`.
6. **An enumeration constant has the type of its enumeration, and so has a macro that only names one.** The constants
   of an enumeration that nothing names have the type C gives them, which is `int` for most.
7. **A `char *` is a `c.Ptr<i8>`**, or a `c.Ptr<u8>` where `char` has no sign, and only a `const char *` is a `c.Str`.
   C code may write through the first, and `c.Str` is for text that is read.
8. **A struct declared inside another without a name** is named after the two: the member `size` of `struct shape` has
   the type `ShapeSize`.
9. **The last comment also lists variables, inline functions, macros with parameters and macros whose value isn't an
   integer**, since a reader looks for those too. A macro that stands for no value, such as an attribute, isn't listed.
10. **A handle type of a struct that the header shows says why it isn't a C record**, in its doc comment.
11. **A doc comment says which addresses point at `const` values in C**, as "In C, `source` points at `const` values.",
    for parameters, results and members, since a `c.Ptr` doesn't show it. The reader then knows that `with_ptr` can
    lend the address. It names the outermost address alone: of a `const char **`, C can write the inner addresses.
12. **The errors start with `stilt:`**, as those of every command do, not `error:`.
13. **The header is read without the target's vector instructions**, so SDL2's headers don't ask for `arm_neon.h`,
    which the pinned clang's archive doesn't hold. No declaration holds a vector.

## Unresolved questions

- Decided on acceptance: one RFC, whose two halves are built one after the other. The C symbol of a foreign function comes
  first, since it is useful alone.
- Decided during implementation: `-D` definitions, by rule 3 of the second half above, and the headers that count when
  `FILE` is directly in `/usr/include`, by its rule 1.
- Open: whether a declaration that already exists can be compared with a header, for packages written by hand. The
  reader of headers gives what it needs, since a command could write the module in memory and compare the two.
