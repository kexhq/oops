---
title: KEXEF-0008
---

The tag `trace` is a plain `let` function, but its body prints. Used in a
guard, it would print while `label` is matching, so the guard is an error as
well as the print itself.

```kex
let trace(parts: [String], values: [Any]) -> String do
  let text = parts.first.or("")
  IO.printLine("log: ${text}")
  text
end

foul label(word: String) -> String do
  match word do
    w when w == trace`stop` => "halt"
    _ => "go"
  end
end

main do
  IO.printLine(label("stop"))
end
```

```
example.kex:3:15: [KEXEF-0001]: Error, cannot call foul function 'IO.printLine' from pure context
  |
3 |   IO.printLine("log: ${text}")
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
example.kex:9:17: [KEXEF-0008]: Error, cannot call tag 'trace' in a guard: it transitively calls foul operations
  |
9 |     w when w == trace`stop` => "halt"
  |                 ^^^^^^^^^^^
```

## Fixing it

Take the print out of `trace` and do it in `label`:

```kex
let trace(parts: [String], values: [Any]) -> String = parts.first.or("")

foul label(word: String) -> String do
  IO.printLine("log: stop")
  match word do
    w when w == trace`stop` => "halt"
    _ => "go"
  end
end

main do
  IO.printLine(label("stop"))
end
```

A tag declared `foul` gives [KEXEF-0006](../KEXEF-0006/) here instead.
