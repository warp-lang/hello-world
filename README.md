<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/warp-lang/.github/main/profile/warp-logo-white.svg">
    <img src="https://raw.githubusercontent.com/warp-lang/.github/main/profile/warp-logo.svg" alt="Warp" width="240">
  </picture>
</p>

# hello-world

`hello-world` is the smallest complete Warp program: one module, one function, and the error case handled where it happens.

**Status: parses.** `warpboot` reads [`main.warp`](main.warp) and reports no diagnostics.

## The program

```warp
module main

// Greets the world, and says so when the write fails.
fn main(args: &List<String>) -> Int effect {io} {
    let line = "hello, world\n"
    let bytes = std::bytes_of(&line)
    match std::stdout_write(&bytes) {
        IoError => 1
        _ => 0
    }
}
```

Today the toolchain parses it and stops there: nothing checks it, and nothing runs it.
