---
name: blood-cli-tools
description: Build a small program, script or package in Blood. Use for starting a new Blood project, a one-file script, reading files and arguments, running a process such as ffmpeg, JSON, or adding packages and limiting what they can access.
---

# Build a tool in Blood

```sh
blood new app && cd app
blood check && blood test && blood run
blood build -o ./app        # a native binary; needs Clang 16+
```

`blood new` writes `package.blood` and `main.blood` at the package root. A single file also runs without a package: `blood run script.blood`.

## A complete command

This pairs with `count` in [blood-language](../blood-language/SKILL.md). It returns an exit code and names every failure.

```blood
namespace app

pub fn main() -> u8 {
    provide { std.sys.Host } {
        let args = std.os.args()
        if args.len() != 1 {
            std.sys.Stdio.eprintln("usage: app FILE")
            return 2
        }
        try {
            let text = std.sys.Fs.read_text(args[0])?
            let total = app.wc.count(text)?
            std.sys.Stdio.write_out("${total.lines} lines, ${total.words} words\n")?
            0
        } catch {
            app.wc.Error.Empty => { std.sys.Stdio.eprintln("empty file"); 1 }
            std.sys.IoError { path, .. } => { std.sys.Stdio.eprintln("cannot read $path"); 1 }
            std.Malformed { .. } => { std.sys.Stdio.eprintln("not UTF-8"); 1 }
        }
    }
}
```

Keep the work in pure functions such as `count`, and keep files, clocks and processes in `main`. Tests then need no real machine.

## Everyday calls

| Job | Call |
|---|---|
| Read, write | `std.sys.Fs.read_text(p)?`, `std.sys.write_text(p, s)?`, `std.sys.Fs.read(p)?` for bytes |
| Folder | `std.sys.Fs.list(p)?`, `std.sys.Fs.make_dir_all(p)?`, `std.path.join(a, b)` |
| Standard input | `std.sys.Stdio.read_all_bytes(std.u64.MAX)?.to_str()?` |
| Run a program | `let cmd = std.sys.command("ffprobe")`, `cmd.args = ["-v", "error", path]`, `std.sys.Process.run(cmd)?.stdout`. A bad exit fails with `std.sys.Nonzero`. |
| JSON | `@derive(std.Json)` on the struct, then `std.json.encode(x)`, `std.json.decode<T>(s)?` |
| Numbers | `std.num.parse_u64(s)?` |

Confirm any call you have not used with `blood guide std` or `blood map --sig`.

## Packages

```sh
blood pkg add csv                       # one of Blood's own packages
blood pkg add github:owner/repo@v1.0.0  # a Git tag or commit
blood pkg why csv
```

- `blood guide packages` lists what exists, and which packages are marked early.
- `caps` on a `Dep` limits host access. Use `caps: []` for pure code. `blood check` refuses a downloaded package that needs more than you granted. Read that message before you widen it.
- Blood's cryptography and TLS packages are unaudited. Do not use them in production.
- Inside the Bloodshot repo, `pkg/` is read-only. Repo tools live in `tools/` and use only `std`.
