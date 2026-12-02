---
title: KEXEF-0006
---

`` logged`stop` `` calls the tag `logged`, which prints. A guard has to be
pure, so it cannot call a `foul` tag, even though `label` itself is `foul`.

```kex
foul logged(parts: [String], values: [Any]) -> String do
  let text = parts.first.or("")
  IO.printLine("log: ${text}")
  text
end

foul label(word: String) -> String do
  match word do
    w when w == logged`stop` => "halt"
    _ => "go"
  end
end

main do
  IO.printLine(label("stop"))
end
```

```
example.kex:9:17: [KEXEF-0006]: Error, cannot call foul tag 'logged' in a guard
  |
9 |     w when w == logged`stop` => "halt"
  |                 ^^^^^^^^^^^^
```

## Fixing it

Build the string before the `match`:

```kex
foul logged(parts: [String], values: [Any]) -> String do
  let text = parts.first.or("")
  IO.printLine("log: ${text}")
  text
end

foul label(word: String) -> String do
  let stop = logged`stop`
  match word do
    w when w == stop => "halt"
    _ => "go"
  end
end

main do
  IO.printLine(label("stop"))
end
```

A foul function called in a guard is [KEXEF-0005](../KEXEF-0005/).
