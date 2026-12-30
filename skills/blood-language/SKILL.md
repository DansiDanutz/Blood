---
name: blood-language
description: Write, read and fix code in the Blood programming language (.blood files, package.blood). Use for Blood syntax, ownership and borrow errors, needs/fails effects, compiler refusals, or porting code from Rust, Swift or TypeScript to Blood.
---

# Write Blood

Blood is a compiled language with ownership, checked effects and no garbage collector. It is new and changes between releases, so **ask the compiler instead of guessing**. This repository pins `0.0.23`.

```sh
./scripts/bloodshot setup
export PATH="$PWD/.toolchain/blood-0.0.23-$(cut -c1-9 scripts/BLOOD_SHA)/bin:$PATH"
blood guide            # laws and workflow
blood guide std        # exact signatures for everyday std calls
blood guide language   # also: ownership, effects, traps, bytes, concurrency, style, naming, ffi
```

On Linux `setup` may end with "NOT ready" and a list of native libraries. The compiler is already installed at that point. Those libraries are only for rendering.

## The loop

1. Find the real signature: `blood map --sig std.text.split_views`, `blood show app.wc.count --sig --callers`. In this repo, use `./scripts/bloodshot catalog "<query>" --json` for engine APIs.
2. Write the smallest version, then `blood check`. Refusals name the rule, the place and often the fix.
3. `blood test`, then `blood lint` at the end. See [blood-testing](../blood-testing/SKILL.md).

## Syntax that differs from what you expect

| You might write | Blood |
|---|---|
| `let mut x = 1;` | `let x = 1`. Locals are mutable. No semicolons. |
| `use a::b;` | No imports. Write the full path: `std.text.join(..)`. |
| `Some(x)`, `Ok(x)` | `.Some(x)`, or `Option.Some(x)` when the type is not known. |
| `x as u64` | `x.to_u64()`. It wraps, so clamp first with `std.num.clamp`. |
| `a + b` on strings | `"$a${b.name}"`, or `s.push(b)`. Bare `$` is written `$$`. |
| `\|x\| x + 1` | `{ x => x + 1 }` |
| `/* .. */` | `//` and `///` only. |
| `v.iter().map(..)` | `v.map { x => .. }`, or `[f(x) for x in v if ok(x)]`. |
| `fn f() -> Result<T, E>` | `fn f() -> T fails { E }` |
| `println!(..)` | `std.sys.Stdio.write_out("..\n")?`. There is no `println`. |

A complete file. `Totals` defaults its fields, and `count` declares how it can fail:

```blood
namespace app.wc

@derive(Copy, Eq, Show)
pub struct Totals { pub lines: u64 = 0, pub words: u64 = 0 }

@derive(Copy, Eq, Show)
pub enum Error { Empty }

pub fn count(text: str) -> Totals fails { Error } {
    if text.len() == 0 { fail .Empty }
    let total = Totals {}
    for line in text.lines() {
        total.lines = total.lines + 1
        for _ in line.split_whitespace() { total.words = total.words + 1 }
    }
    total
}
```

## Ownership in five lines

- A plain parameter is a read borrow. `mut x: T` may write. `move x: T` takes it.
- Say it again at the call: `f(mut x)`, `f(move x)`. A method receiver does this for you.
- `v[i]` and `s[a..b]` are views. While a view is in use, its owner cannot change.
- Views cannot leave the block that owns the data. Use `.clone()`, `.to_owned()` or `.to_vec()` to keep a copy.
- `linear` values (files, tasks) must be closed or handed on exactly once. Pair them with `defer`.

## Effects

`needs { .. }` lists the services a function uses. `fails { .. }` lists its error types. The return type comes first: `fn load(p: str) -> str needs { std.sys.Fs } fails { std.sys.IoError, std.Malformed }`.

- `?` passes a failure up. `??` supplies a default. `try { .. } catch { E.Bad => .. }` handles it.
- `main` and tests are the only roots that wire the real machine: `provide { std.sys.Host } { .. }`.
- Name the errors you catch. In this repo, a silent catch-all fails lint.

## Read the refusal

| Code | Usual fix |
|---|---|
| `dot_call`, `unbound_name` | The method does not exist. The message lists real ones. Check `blood map --sig`. |
| `untyped_literal` | `let x: u64 = 5` or `5u64`. |
| `moved_read_param` | Take `move x: T`, or clone. |
| `live_view` | Finish with the view before changing its owner, or clone the piece you need. |
| `use_after_move` | Borrow instead, or clone before the move. |
| `view_escapes` | Return an owned value. |
| `unhandled_failure` | Add the type to `fails`, or catch it. |
| `service_wiring` | Add `needs { S }`, or `provide` it at the root. |

`blood guide traps` has the rest, including runtime traps such as `integer_overflow` and `bounds_check`.

## House style in this repo

Mark every item and field `pub` or `priv`. Use `///` headers as contracts. Name types with the closed suffixes in the [glossary](../../docs/GLOSSARY.md). No Python anywhere, not even inline. Read [the style guide](../../docs/style.md) before adding public API.
