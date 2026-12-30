---
title: KEXEP-0075
---

`if let` tests whether a value fits a pattern, and the two have an `=` between
them. It is missing here.

```kex
main do
  let scores = [3, 5]
  if let Just(first) scores.first
    IO.printLine(first)
  end
end
```

```
example.kex:3:22: [KEXEP-0075]: Error, expected '=' after pattern in 'if let', got LowerIdent [scores]
  |
3 |   if let Just(first) scores.first
  |                      ^^^^^^
```

## Fixing it

```kex
main do
  let scores = [3, 5]
  if let Just(first) = scores.first
    IO.printLine(first)
  end
end
```
