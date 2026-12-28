- Status: stable, in 2027.1.1
- Number: 0003
- Author: Eyusd
- Edition: 2027, as an additive change
- Pull request: none yet
- Tracking issue: none yet

# Scoped network handles

## Summary

`std.net` gains `with_connection`, `with_listener` and `with_socket`. Each opens a handle, gives it
to a callback, and closes it when the callback returns or raises, so a program that uses them
never leaks a connection and never closes one twice. No type changes, and no linear types.

## A plain example

```stilt
use std.net
use std.io

fn fetch(host: str, path: str) -> str / {io, raise<io.IoError>} {
  try net.with_connection(host, 80, |inout s| {
    try s.write("GET {path} HTTP/1.1\r\nHost: {host}\r\nConnection: close\r\n\r\n")
    s.read_all()
  })
}
```

What it does: it returns the response, and the connection is closed on every way out of the
callback, including a raise from `write`, which passes through to `fetch`'s caller.

What goes wrong without the feature: today the program writes `var s = try net.connect(host, 80)`,
then must call `s.close()` on every path. A raise from `write` skips the close, and the
connection stays open until the program ends. A function can't close on that path itself: a
raise that passes through belongs to its caller, so a `catch` around it is E0506
([effects.non-escaping-parameters](https://github.com/stilt-lang/stilt/blob/main/reference/12-effects.md#effects.non-escaping-parameters)).

## Motivation

Critique of Stilt's value semantics often lands here: a handle is a copyable `{ id: i64 }`, so
nothing in the types says it is closed exactly once. Most of that is already safe. Handles are
numbered once and never reused, so a stale copy of a closed stream reads as at its end and its
writes raise, and it can never reach another connection
([std.net-streams](https://github.com/stilt-lang/stilt/blob/main/reference/17-std.md#std.net-streams)). What remains is the
leak on an early exit, which servers and clients of `std.http` hit first. A scope fixes it where
the handle is made, and needs no new kind of type: affine and linear types were rejected for
Stilt ([values.consumed-parameters](https://github.com/stilt-lang/stilt/blob/main/reference/05-values.md#values.consumed-parameters)).

It is not a general `defer`, and it doesn't stop a callback from copying the handle out. A copy
that outlives the scope reads as closed, which is defined behaviour.

## The rules

```diff
+<a id="std.net-scopes"></a>
+`with_connection(host, port, f)` connects as `connect(host, port)` does, calls `f` with the
+stream `inout`, closes the stream, and gives what `f` returned. `with_listener(host, port, f)`
+and `with_socket(host, port, f)` do the same with `listen` and `socket`. The handle is closed
+when `f` returns, and when a raise passes through `f`, before the raise reaches the caller. A
+handle that `f` closed itself isn't closed again. `f` is a non-escaping parameter, so its effects
+pass through ([effects.non-escaping-parameters](12-effects.md#effects.non-escaping-parameters)).
+The three functions are native and have the capability `net`. A failure to open raises as
+`connect`, `listen` and `socket` do, and `f` isn't called.
```

The paragraph joins `std.net`'s ([std.net](17-std.md#std.net)). The signatures are:

```stilt
pub fn with_connection<T>(host: str, port: i64, f: fn(inout Stream) -> T) -> T / {io, raise<io.IoError>}
pub fn with_listener<T>(host: str, port: i64, f: fn(inout Listener) -> T) -> T / {io, raise<io.IoError>}
pub fn with_socket<T>(host: str, port: i64, f: fn(inout Socket) -> T) -> T / {io, raise<io.IoError>}
```

Facts: each allocates, as every function of a native that the Reference doesn't list does
([facts.native-allocation](https://github.com/stilt-lang/stilt/blob/main/reference/15-facts.md#facts.native-allocation)), and has `net`.

Conformance tests (`net/` runs against a local listener, as the suite's other network tests do):

- `net/with_connection.lt`: the callback's value, a raise from inside passing through, and the
  peer reading to its end once the scope is left, in both cases.
- `net/with_listener.lt`: a port that is free again after the scope.
- `net/scoped_close_once.lt`: a callback that calls `close()` itself.

## The error tax

**Keeping the handle.** There's no new error. The likeliest mistake is to try to keep it:

```stilt
var kept = net.Stream { id: 0 }
try net.with_connection(host, 80, |inout s| { kept = s })
try kept.write("late") // raises Other: the stream is closed
```

The closure's body writes only its own copy of `kept` ([expressions.capture](https://github.com/stilt-lang/stilt/blob/main/reference/08-expressions.md#expressions.capture)), so
`kept` stays `{ id: 0 }`, and `kept.write` raises as a write to a handle that no connection
holds. This RFC adds no diagnostic for it: the copy is defined, and harmless.

**Returning the handle.** `net.with_connection(h, 80, |inout s| s)` gives a closed stream.
Defined, and no diagnostic, since a value can't be told apart from a closed one by its type.

**Raising from inside.** The connection is closed before the raise reaches the caller, which is
the point.

## Compatibility

- Additive, edition 2027. `connect`, `listen` and `socket` stay.
- API of `std`: three new functions, a change to the library's contract.

## Alternatives

- **A `defer` or `finally` in the language.** General, but it adds a statement whose order of
  running is a new rule, and it would have to interact with handlers and `try`.
- **Affine or linear handle types.** Rejected by Stilt's value model.
- **A view type for handles,** so that the handle can't escape the callback. Views are windows
  into a source value ([views.what-view-is](https://github.com/stilt-lang/stilt/blob/main/reference/13-modes.md#views.what-view-is)), and a handle has no source; it would
  stretch the concept for a guarantee that ids already give.
- **An inferred fact, "opens a handle it doesn't close".** Possible later, but it needs an
  analysis across functions, unlike the scope.
- **Do nothing.** Leaks on raise remain.

## Unresolved questions

- Before acceptance: whether `std.fs` should gain a file handle with the same scope, since today
  it reads and writes whole files and has no handle to leak.
