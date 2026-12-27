- Status: accepted
- Number: 0010
- Author: Eyusd
- Edition: none: a change to the toolchain, not to the language
- Pull request: none yet
- Tracking issue: none yet

# A WebAssembly target with sockets: `wasm32-wasip3`

## Summary

`stilt build` gains the target `wasm32-wasip3`, which writes a WebAssembly component for WASI 0.3. On it,
`std.net` and `std.http` work, `task.threads()` runs tasks that wait at the same time, and a program ends
with every status it can end with elsewhere. `std.process` still raises `PermissionDenied`, and `std.par`
still runs in order. `wasm32-wasip1` stays, and stays the target that the documentation shows first. There
is no `wasm32-wasip2`.

The work should start when four conditions hold, which can't be before 18 March 2027 at Rust's release
dates. They are in "When", with the date and the source of each.

## A plain example

```stilt
use std.http
use std.io
use std.task

fn title(url: str) -> str / {io, raise<io.IoError>} { … }

fn main() / io {
  with task.threads() {
    let pages = ["http://example.com/", "http://example.org/"]
    let tasks = pages.map(|url| task.spawn(|| try title(url) catch e => "{e}"))
    for t in tasks { print(t.await()) }
  }
}
```

```console
$ stilt build --release --target wasm32-wasip3 titles.lt
$ wasmtime run -S inherit-network titles.wasm
```

What it does: it fetches the two pages at the same time, as it does on macOS and Linux, and prints the
titles in order.

What goes wrong without the feature: with `wasm32-wasip1` the program builds, and each fetch raises
`PermissionDenied`, because WASI preview 1 opens no socket
([wasm.what-std-reads](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#wasm.what-std-reads)).

## Motivation

WebAssembly outside the browser is mostly used to run a service or a plugin in a sandbox. A service needs
a socket. Today a Stilt service can't be one, whatever runtime it runs in.

What it is not for: browsers, whose shims give preview 1; libraries as components with typed exports, which
need an interface language and their own RFC; and parallelism, which WASI 0.3 doesn't have.

### Why not `wasm32-wasip2`

It deserves a fair hearing, because it is close. The runtime library of `stilt` builds for it with no
change. A Stilt program linked as a WASI 0.2 component, in a toolchain directory altered by hand, ran under
the wasmtime that the repository pins and printed what its `wasm32-wasip1` module prints. A Rust program
opened a listener and a connection there. Three things count against it:

- **Tasks would stay in order.** Rust's `std::thread` gives an error on it, so a server answers one
  connection at a time, and one slow client stops it.
- **It may be the shorter-lived target.** Rust keeps all three WASI targets "in the near-to-medium term".
  The author of its proposal for 0.3 expects that 0.2's could go before preview 1's, and says that this is
  "still just conjecture" ([compiler-team #1001](https://github.com/rust-lang/compiler-team/issues/1001)).
- **The work isn't shared.** Its stack pointer is a global and its resuming handlers would need Asyncify, as
  in preview 1. On 0.3 both change, as "What it takes" says. So little of what is written for 0.2 would serve 0.3.

If someone needs sockets before the middle of 2027, it is the fallback.

## When

| Condition | State on 27 December 2026 | Earliest |
| --- | --- | --- |
| WASI has cooperative threads | WASI 0.3.0 was released on 11 June 2026, and 0.3.3, which adds them, on 8 December ([releases](https://github.com/WebAssembly/WASI/releases)) | met |
| wasmtime runs them without a flag | Off in 52.0.1. On in the main branch since 9 December ([wasmtime #15648](https://github.com/bytecodealliance/wasmtime/pull/15648)), whose author aims at 53. wasmtime releases on the 20th of each month ([schedule](https://docs.wasmtime.dev/stability-release.html)) | 20 January 2027 |
| Rust's standard library starts threads on the target | `wasm32-wasip3` is tier 2 since 1.100, and `std::thread::spawn` is an error on it ([platform support](https://doc.rust-lang.org/nightly/rustc/platform-support/wasm32-wasip3.html)). What lands now is in 1.103 | 18 March 2027 |
| Stilt pins clang 23 and that Rust | It pins clang 22.1.8 and Rust 1.99. The target needs LLVM 23 | its own work |

The third is the one that may slip. Rust's page expected it by the end of 2026, and it isn't there. Work
that doesn't depend on it can start before: clang 23, and the order of the link steps. The reference runtime
should be a wasmtime with long support, since other versions are supported for two months. The next is 60, due
on 20 August 2027. So a Stilt release in the second half of 2027 is the realistic one.

One fact makes waiting longer than that costly. Since 1.101, Rust's own CI tests `wasm32-wasip3` and no
longer `wasm32-wasip1` ([rust #163132](https://github.com/rust-lang/rust/pull/163132)), so the target that
Stilt depends on today is the less tested of the two from now on.

## The rules

In the section on WebAssembly of [Builds](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#wasm.target):

```diff
 <a id="wasm.target"></a>
 `stilt build --target wasm32-wasip1`, with or without `--release`, writes a WebAssembly module,
 `NAME.wasm`. The module is a WASI command that imports only WASI preview 1's `wasi_snapshot_preview1`
-functions. Both builds are made through C, …
+functions. `--target wasm32-wasip3` writes a component, `NAME.wasm`, that exports `wasi:cli/run` and
+imports only interfaces of WASI 0.3's `wasi:cli/command`. The paragraphs of this section hold of both
+targets where they name neither, and "module" then means the component too. Both builds are made through
+C, …
-`--lib` with this target is an error that names the target.
+`--lib` with either target is an error that names the target.
```

```diff
 <a id="wasm.same-meaning"></a>
-A program built for `wasm32-wasip1` means what it means on every other target …
+A program built for WebAssembly means what it means on every other target …
-The target's **reference runtime** is wasmtime, …
+Both targets' **reference runtime** is wasmtime, …
```

```diff
 <a id="wasm.what-std-reads"></a>
-Every native of `std` works through WASI preview 1. …
+Every native of `std` works through WASI. …
-WASI preview 1 runs no other program and opens no socket. So on this target, every command of
-`std.process` raises `PermissionDenied` with its program
-([std.process-starting](17-std.md#std.process-starting)). `net.lookup` raises it with its host, and
-`net.connect` and `net.listen` with their `host:port` ([std.net-listeners](17-std.md#std.net-listeners)).
+WASI runs no other program, so every command of `std.process` raises `PermissionDenied` with its program
+([std.process-starting](17-std.md#std.process-starting)). WASI preview 1 opens no socket. So on
+`wasm32-wasip1`, `net.lookup` raises `PermissionDenied` with its host, and `net.connect` and `net.listen`
+with their `host:port` ([std.net-listeners](17-std.md#std.net-listeners)). On `wasm32-wasip3`, `std.net`
+works as on every other target, with the addresses that the runtime grants, as wasmtime does with
+`-S inherit-network`. One that it doesn't grant raises `PermissionDenied` in the same way.
```

```diff
 <a id="wasm.tasks-in-order"></a>
-On this target, `task.threads()` runs each task and each scope's function in order, where `spawn` starts
-it, as `task.sequential()` does. …
+On `wasm32-wasip1`, `task.threads()` runs each task and each scope's function in order, where `spawn`
+starts it, as `task.sequential()` does. On `wasm32-wasip3`, it runs them at the same time, and one runs
+while the others wait: for a file, the network, the clock, standard input, another task or a `when`. A task
+that never waits lets no other run until it ends. …
-`std.par` runs its closures in order on one thread. Both give the sequential run, …
+On both, `std.par` runs its closures in order on one thread. All of these give the sequential run, …
```

```diff
 <a id="wasm.exit-statuses"></a>
-WASI preview 1's `proc_exit` takes a status only below 126. So under the reference runtime, …
+On `wasm32-wasip3`, a program ends with the statuses of every other target. WASI preview 1's `proc_exit`
+takes a status only below 126. So on `wasm32-wasip1`, under the reference runtime, …
```

```diff
 <a id="wasm.conformance-runs"></a>
-The conformance suite's run tests run as `wasm32-wasip1` release builds under the reference runtime. …
-The tests of `std.process`, `std.net` and `std.http`, in `conformance/process/`, `conformance/net/` and
-`conformance/http/`, are left out. …
+The conformance suite's run tests run as release builds of both targets under the reference runtime. …
+The tests of `std.process`, in `conformance/process/`, are left out. So are those of `std.net` and
+`std.http`, in `conformance/net/` and `conformance/http/`, on `wasm32-wasip1`. …
```

[c.shared-library](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.shared-library) and
[c.build-targets](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#c.build-targets) say "WebAssembly's targets" where they name
`wasm32-wasip1`. [wasm.handlers-that-resume](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#wasm.handlers-that-resume) and
[wasm.limits](https://github.com/stilt-lang/stilt/blob/main/reference/20-builds.md#wasm.limits) keep their words, and the second gains the size of a task's
stack once it is measured.

Tasks need no rule of their own. A program's output and status are those of its sequential run under every
handler ([tasks.same-output-under-every-handler](https://github.com/stilt-lang/stilt/blob/main/reference/14-tasks.md#tasks.same-output-under-every-handler)), and how two tasks' uses of the
network interleave is already outside its meaning
([tasks.unordered-io](https://github.com/stilt-lang/stilt/blob/main/reference/14-tasks.md#tasks.unordered-io)). Cooperative threads are one more way to give that.

### What it takes

The parts of the toolchain that change, and what was found by trying each on 0.2:

- **A last step of the link.** `rust-lld` writes a module, and `wasm-component-ld` or its library makes the
  component from it. The one in Rust's toolchain is 4.6 MB, which each host's archive would gain. The module
  must export `cabi_realloc`, or the step fails.
- **Resuming handlers.** `wasm-opt` adds Asyncify after the link today, so a component made by the linker
  fails with `module requires an import interface named asyncify`. On 0.3 a handler's body can run on a
  thread of the component instead, with `thread.suspend-then-resume`
  ([Concurrency](https://github.com/WebAssembly/component-model/blob/main/design/mvp/Concurrency.md)). That removes Asyncify, and binaryen, from this target.
  Otherwise the component is made after `wasm-opt`.
- **The stack pointer.** On this target it is in a slot of the component's context, and not in the global
  `__stack_pointer`, which `compiler/stilt-codegen-c/src/assemble.rs` reads and sets.
- **The runtime's threads.** `task.threads()` keeps its pool for native targets. This target takes the same
  code with a thread for each task and no work stealing.
- **Pinned files.** A second sysroot from wasi-sdk 35 or later, and a wasmtime of at least 53.
- **`just cross`** runs one more target, about as long as `wasm32-wasip1`'s run.

Tests: `compiler/stilt-cli/tests/wasm.rs` gains, for the new target, both builds, the component's imports, a
listener and a connection in one program, an address that isn't granted, a server that answers a second client
while the first waits, `exit` with 126, 134 and 255, and a program of `std.process`, refused.
`just cross` runs `conformance/net/` and `conformance/http/`.

## The error tax

**The target in between.** The likeliest guess, since Rust has it:

```text
error: invalid value 'wasm32-wasip2' for '--target <TARGET>': the targets are aarch64-macos, x86_64-linux, aarch64-linux, wasm32-wasip1 and wasm32-wasip3
  A program that opens sockets needs wasm32-wasip3, and a runtime of WASI 0.3, such as wasmtime 53.
```

**The network isn't granted.** The program builds and raises. The text of an error that `main` lets through
names the address, as on every target:

```text
error: PermissionDenied("example.com:80")
```

The documentation of the target says first that the runtime grants the network, with wasmtime's flag.

**A C library.** E0612 with the target's name, as today for `wasm32-wasip1`.

**A runtime that is too old.** `wasmtime` before 46 refuses the file with a message of its own, which
`stilt` can't change. The last line of `stilt build` for this target says which runtime the file needs:

```text
titles.wasm: a component for WASI 0.3, which wasmtime 53 or later runs
```

## Compatibility

- Additive. `wasm32-wasip1` doesn't change: its modules, the runtimes that run them, its tests.
- Scripts see a new value of `--target`.
- `stilt migrate` has nothing to do.
- A package needs no change to build for the new target, and nothing in a program can tell the two apart but
  what they can reach.

## Alternatives

- **Replace `wasm32-wasip1`.** Node's `node:wasi` takes only preview 1 ([documentation](https://nodejs.org/api/wasi.html)),
  and the browsers' shims implement it, the site's own runner among them.
- **`wasm32-wasip2`, now.** See "Why not".
- **Preview 1 made into a component by wasmtime's adapter.** The adapter gives preview 1's functions, and
  those have no `connect`.
- **Sockets through a runtime's own extensions of preview 1**, as WasmEdge's and Wasmer's. Each program would
  then run in one runtime.
- **Wait for WASI 1.0.** The roadmap gives it no date ([roadmap](https://wasi.dev/roadmap)).
- **Do nothing.** Stilt keeps a target that its own dependencies test less with each release.

## Unresolved questions

- Before implementation: whether the Rust standard library's `exit` gives the status to WASI. The interface has
  had `exit-with-code` as a stable function since 0.3.0 and 0.2.12, but a Rust 1.99 program for 0.2 that exits
  with 200 ended with 1.
- During implementation: the memory of a task's stack, and how many tasks can wait at once in 4 GiB.
- During implementation: how `when` and `task.scope` wait without blocking the whole component.
- Before release: the size of a small program, against its `wasm32-wasip1` module.
