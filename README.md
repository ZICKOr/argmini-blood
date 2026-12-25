# argmini

![argmini banner](assets/banner.svg)

Tiny CLI argument parser for **Blood** (`.blood`) libraries/apps.

## Why it helps Blood developers

Blood gives `std.os.args()` (raw `Vec<str>`), but no built-in argument parser. `argmini` gives a small, pure parser so Blood CLI apps don’t hand-roll flag/positional parsing.

- Pure function: `parse([str]) -> Parsed` (easy to test)
- Works with `std.os.args()` output (`view_of()`)
- Handles common cases: `--key value`, `--key=value`, `--flag`, positional args, `--`

## API

```blood
pub struct Parsed {
    pub pos: Vec<str>          // positional args
    pub flags: std.Map<str, str> // --key value / --key=value
    pub opts: std.Set<str>      // boolean flags like --verbose
}

pub fn parse(args: [str]) -> Parsed
pub fn has(p: Parsed, name: str) -> bool      // flag present?
pub fn get(p: Parsed, name: str) -> Option<str> // flag value
```

## Example

```blood
namespace demo

fn main() needs { std.sys.Env, std.sys.Stdio } fails { std.sys.IoError } {
    let args = std.os.args()
    let p = argmini.parse(args.view_of())

    let name = argmini.get(p, "name") ?? "world"
    let verbose = argmini.has(p, "verbose")

    let out = "hello, $name\n"
    std.sys.Stdio.write_out(out)?
}
```

Run:

```sh
blood run -- --name Zinzi --verbose
# hello, Zinzi
```

## Dev / test

```sh
blood test --engine vm
blood check
blood lint
```

## Limits (mini by design)

- No short flags (`-v`)
- No typed parsing (values are `str`; parse with `std.num.parse_i64` etc.)
- No required/usage schema
- `--key value` is greedy: if next token doesn’t start with `-`, it’s treated as the value. Put boolean flags last, or use `--` before positionals.

