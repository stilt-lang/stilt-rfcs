- Status: stable, in 2027.1.1
- Number: 0004
- Author: Eyusd
- Edition: none: a change to the toolchain, not to the language
- Pull request: none yet
- Tracking issue: none yet

# Libraries that coexist, and shared libraries

## Summary

`stilt build --lib` writes a static library whose only global symbols are its exported functions.
The program's own functions, the standard library and the runtime inside it are private to it.
So any number of Stilt libraries link into one C program, each with a runtime of its own, and
`stilt_runtime_once`, which made the linker refuse a second library, goes. A new flag,
`--shared`, writes the same library as a shared library, `libNAME.so` or `libNAME.dylib`.

## A plain example

```stilt
// codec/main.lt
pub extern fn codec_checksum(n: i64) -> i64 { (n * 31) % 1_000_003 }
```

```stilt
// search/main.lt
pub extern fn search_score(a: i64, b: i64) -> i64 { a * 2 + b }
```

```c
// app.c
#include "codec.h"
#include "search.h"
#include <stdio.h>
int main(void) { printf("%lld\n", (long long)(codec_checksum(7) + search_score(1, 2))); }
```

```console
$ stilt build --lib codec -o out/codec && stilt build --lib search -o out/search
$ cc app.c -Iout out/libcodec.a out/libsearch.a -o app && ./app
221
```

What goes wrong without the feature: today the link fails, because each library defines
`stilt_runtime_once`, and the two runtimes and standard libraries define the same symbols
([c.static-library](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.static-library)). A team that ships two components written in
Stilt must build them as one library, from one program.

With `--shared`, the same two libraries are `libcodec.dylib` and `libsearch.dylib`. A fix to
either, its runtime included, reaches the C program by replacing the file, without relinking it.

## Motivation

A language that compiles to C libraries is used piece by piece: one component of a larger C,
C++, Python or Swift program at a time. The second component is where today's rule bites. The
critique that prompted this RFC also asked for dynamic linking, so that a library's security fix
needs no relink of its users.

What it is not: a stable ABI between Stilt libraries. Two libraries share nothing but C values,
as today, and each has its own heap, tasks and shared values. A value made by one never reaches
the other except through an exported function's C types. The stable boundary stays the C one
(see "Why Stilt is this way", Calling C).

## The rules

```diff
 <a id="c.static-library"></a>
 `stilt build --lib PATH`, with or without `--release`, writes a static library and a header.
 The library holds the program's exported functions and everything they reach, the runtime
-among it. … The library defines `stilt_runtime_once`, so the linker of a C program that links
-two Stilt libraries rejects it. …
+among it. Its exported functions are its only global symbols: everything else in it is local to
+it, so a C program may link any number of Stilt libraries, each with a runtime of its own. Two
+libraries share no heap, no task and no shared value, and each makes its own runtime ready at its
+first call ([c.calls-from-c](#c.calls-from-c)). Two libraries that export the same name are
+rejected by the C program's linker, as two C libraries are. …
```

```diff
+<a id="c.shared-library"></a>
+`stilt build --lib PATH --shared` writes a shared library and a header: `DIR/libNAME.dylib` on
+macOS and `DIR/libNAME.so` on Linux, with the header of a static library. Its exported functions
+are its only exported symbols. It needs no other Stilt file at run time: the runtime is inside
+it. `--shared` without `--lib` is an error that names the flag, and so is `--shared` with
+`--target wasm32-wasip1`, whose modules load no library. [builds.same-bytes](#builds.same-bytes)
+holds of a release build's shared library as of its static one.
```

The output of a library's functions still goes where the program's goes, a line at a time, and
reaches its file when each call returns ([c.calls-from-c](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.calls-from-c)), so two libraries
writing to standard output interleave by call, never inside a line.

Tests (the toolchain's tests of libraries, `compiler/stilt-cli/tests/library.rs`, since no
Stilt program calls from C):

- two static libraries linked into one C program, each called from two threads, each panicking
  into its own report;
- two shared libraries loaded by one C program, and one of them replaced between two runs;
- `--shared` without `--lib`, and with the WebAssembly target, refused;
- the global symbols of a library: its exports and nothing else.

## The error tax

**Two libraries that export one name.** The C linker reports the duplicate, as for any two C
libraries. `stilt build` can't see the other library, so no Stilt diagnostic applies; the
documentation of `--lib` says to give exported names a prefix.

**`--shared` alone.**

```text
error: `--shared` writes a library, so it needs `--lib PATH`
  stilt build --lib . --shared
```

**`--shared` for WebAssembly.**

```text
error: a `wasm32-wasip1` module loads no library, so `--shared` can't build for it
```

## Compatibility

- A C program that links one Stilt library links as before. One that tried to link two was
  rejected and now links.
- A C program that called a runtime symbol of a Stilt library, which no header declared, no
  longer finds it.
- Scripts that use `--lib` see the same files. `--shared` is new.

## Alternatives

- **One runtime shared by every library,** as `libstilt_runtime.so` next to each library. It
  saves memory, but two libraries then share one heap, one task pool and one set of reference
  counts, built by possibly different compiler versions, which is the stable ABI this design
  avoids.
- **Keep the refusal.** Safe, and the cost is one Stilt library per C program.
- **A flag to choose private or global symbols.** A strategy no program can tell apart, which
  the command line leaves to the toolchain.

## Settled while implementing

- **Renamed, not local.** Making every name but the exports local needs each library merged into one
  object. The bundled linker can't merge Mach-O objects, and a merger of our own would have to join
  sections and carry arm64 relocations, thread-locals and unwind tables across. Instead, every name
  a library defines but its exports' starts with a prefix of its own, `stilt_` and 16 hexadecimal
  digits of a hash of the library's name and its program's objects, after Mach-O's leading `_`
  (c.library-names). Relocations name symbols by index, so only the string table changes, the same
  way in ELF and Mach-O, with no linker, and cross-building is kept. The names stay global, but no
  two libraries share one, which is what lets them coexist. Decided by the author when the merger
  turned out to be the larger risk.
- **Hidden symbols wouldn't have done it.** A hidden symbol in an archive's member stays global to a
  static link.
- **The runtime holds no state shared across copies:** each copy's statics and thread-locals are its
  own. Signal handlers are set only by an executable's start. A panic in a library ends the
  process, as before, and reports its own library's file.

## Unresolved questions

- Before release: the memory each extra runtime costs, against `small-runtime`'s 0.25 MB.
