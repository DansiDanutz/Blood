---
name: blood-testing
description: Work on Blood code inside this repository. Use for finding the pinned compiler, writing tests, replaying a failing seed, tracking down a trap, following the house rules, or running the repository checks. Pair it with the official blood skill for the language itself.
---

# Write and test Blood in this repository

The [official Blood skill](../blood/SKILL.md) covers the language, the standard library and packages. It is an unchanged copy from the `0.0.23` compiler that this repo pins. This page adds what is specific to the repo.

## Find the compiler

```sh
./scripts/bloodshot setup
export PATH="$PWD/.toolchain/blood-0.0.23-$(cut -c1-9 scripts/BLOOD_SHA)/bin:$PATH"
blood guide list
./scripts/bloodshot catalog "Scene3D.diffuser" --limit 3 --json    # find an engine API
```

On Linux `setup` may end with "NOT ready" and a list of native libraries. The compiler is installed by then; the libraries are for rendering.

When the pinned version changes, replace `skills/blood/` with the new compiler's `bin/share/skill` folder, without its two large `.sig` files. A skill for a newer compiler describes syntax this one may refuse.

## House rules

Mark every item and field `pub` or `priv`. Write contracts in `///` headers. Name types with the closed suffixes in the [glossary](../../docs/GLOSSARY.md). No Python anywhere, not even inline. Name the errors you catch, because a silent catch-all fails lint. Read [the style guide](../../docs/style.md) before adding public API.

## Write a test

Put tests in `wc_tests.blood` beside `wc.blood`, in the same namespace. They are shown together here. Tests may use `?` without declaring `fails`.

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

test "counts lines and words" {
    assert count("cut on\nthe beat")? == Totals { lines: 2, words: 4 }
}

test "empty input fails" {
    let failed = try { let _ = count("")?; false } catch { Error.Empty => true }
    assert failed
}
```

```sh
blood test                      # everything
blood test wc.blood             # its sibling tests and direct callers
blood test -k words             # by name; exit code 2 means nothing matched
blood test --failed             # only what failed last time
blood test --list
```

## Keep tests off the real machine

| Need | Provide |
|---|---|
| Files | `provide { std.sys.MemFs } { .. }` |
| A real folder | `provide { std.sys.Host }`, `let t = std.r#test.TempDir.with_prefix("cut")?`, then `t.close()?` |
| Fixed time | `std.sys.Clock.Fixed`, or `Clock.Test` with `Clock.TestControl` |
| Captured output | `std.sys.Stdio.Capture` with `Stdio.CaptureControl` |
| Environment | `std.sys.Env.Test` |

## Find the case you did not think of

- `test "rt" (seed: u64) { .. }` runs seeds 0 to 7. `--seeds 0:200` widens it, `--seed 17` replays one.
- `test "rt" (seed: u64, mut t: std.Tape) { .. }` draws input from `t`. Run `--fuzz 5000` or `--fuzz 20s`. A failure prints a token: `blood test --replay bt1_..`.
- `pkg/verify` adds shrinking properties and model checks. See `blood guide testing`.

## Debug

1. `dbg(expr)` prints and returns the value. Remove it before you commit.
2. `blood test --trace "<name>" --seed 3` shows frames and the last 256 events.
3. A trap names its cause: `integer_overflow`, `bounds_check`, `utf8_boundary`, `requires_violation`. Built programs exit 101 on a trap and 1 on an uncaught failure.
4. For C code behind FFI, run with `--asan` or `--ubsan`.

## Make it faster only after measuring

Run `blood profile <entry> --release`, then `blood bench`. The usual cause is a hidden copy: `v.get(i)`, `m.get(k)` and `filter` clone. Use `v[i]`, `get_view` and `retain`. Put `@budget(max_heap_allocs: 0)` on a private test wrapper to hold the gain.

## In the Bloodshot repository

```sh
./scripts/bloodshot test --only src/edit    # while iterating
./scripts/bloodshot static                  # fast layout and hygiene checks, no compiler
./scripts/bloodshot check                   # the full gate, once at the end
```

Write fixtures under `target/`. Test files end in `_tests.blood` and export nothing. Lint allows no warnings and no advice. After changing a shader, layer, text or effect, also run `./scripts/bloodshot pictures` on a Mac.
