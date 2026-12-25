# argmini

![argmini banner](assets/banner.svg)

[English](README.md) | [العربية](README.ar.md)

Tiny, predictable CLI argument parser for **Blood** (`.blood`) libraries/apps.

## Why it helps Blood developers

Blood gives `std.os.args()` (raw `Vec<str>`), but no built-in argument parser. `argmini` turns raw args into flags, values, and positionals without hand-rolled loops — and without the classic `--verbose file.txt` greedy-value bug.

- Pure functions: easy to test, no FFI/host needs
- Works with `std.os.args()` (`args.view_of()`)
- Supports `--flag`, `-f`, `--key=value`, declared `--key value` / `-k value`, positional args, and `--`

## Install

From your Blood project folder:

```sh
blood pkg add github:ZICKOr/argmini-blood@v0.2.0 --name argmini
blood pkg lock
```

Then use it as `argmini.parse(...)`. The `--name argmini` flag is needed because the repository name contains a hyphen.

Or add it manually to `package.blood`:

```blood
deps: [
    Dep {
        name: "argmini"
        source: .Git {
            url: "https://github.com/ZICKOr/argmini-blood.git"
            tag: "v0.2.0"
        }
    }
]
```

## Two parsers

### 1. `parse(args)` — boolean flags + `--key=value`

```blood
let p = argmini.parse(args.view_of())
// --verbose file.txt  =>  opts has "verbose", pos = ["file.txt"]
// --count=3           =>  flags["count"] = "3"
```

### 2. `parse_with_values(args, value_keys)` — declared value options

```blood
let p = argmini.parse_with_values(args.view_of(), ["name", "count"])
// --name Zinzi --verbose file.txt  =>  flags["name"] = "Zinzi", opts has "verbose", pos = ["file.txt"]
// -n Zinzi -v file.txt            =>  flags["n"] = "Zinzi", opts has "v", pos = ["file.txt"]
// --name=Zinzi                    =>  flags["name"] = "Zinzi"
```

`value_keys` are plain names (no leading dashes). Unknown `--flag` / `-f` tokens stay boolean flags, so positionals after them are never swallowed.

## API

```blood
pub struct Parsed {
    pub pos: Vec<str>             // positional args
    pub flags: std.Map<str, str>  // options that take values
    pub opts: std.Set<str>        // boolean flags
}

pub fn parse(args: [str]) -> Parsed
pub fn parse_with_values(args: [str], value_keys: [str]) -> Parsed
pub fn has(p: Parsed, name: str) -> bool        // present as flag or option
pub fn get(p: Parsed, name: str) -> Option<str> // value for an option
```

## Example

```blood
namespace demo

fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError } {
    let args = std.os.args()
    let p = argmini.parse_with_values(args.view_of(), ["name"])

    let name = argmini.get(p, "name") ?? "world"
    let verbose = argmini.has(p, "verbose")
    let file = if p.pos.len() > 0 { p.pos[0] } else { "(none)" }

    let out = "hello, $name\n"
    if verbose {
        out.push("file: ")
        out.push(file)
        out.push("\n")
    }
    std.sys.Stdio.write_out(out)?
}
```

Run:

```sh
blood run -- --name Zinzi --verbose file.txt
# hello, Zinzi
# file: file.txt
```

## Rules

- `--` ends option parsing; everything after it is positional (including `--not-a-flag`)
- `-` alone is a positional argument (e.g. stdin)
- `--key=` sets an empty value
- A declared value option with no following value is recorded in `opts` (so `has` is true, `get` is `.None`), rather than consuming the next flag
- A value that starts with `-` must use the `--key=value` form (e.g. `--count=-5`)

## Dev / test

```sh
blood test --engine vm
blood check
blood lint
```

## Limits (mini by design)

- No short-flag clustering (`-abc`), no `-k=value` short form
- No automatic aliases (`-n` and `--name` are separate keys)
- No typed parsing, required options, help/usage generation, or subcommands
