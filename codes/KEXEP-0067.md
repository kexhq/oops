---
title: KEXEP-0067
---

`scores[0]` reads one item of a list, and the `]` is missing.

```kex
main do
  let scores = [3, 5]
  IO.printLine(scores[0)
end
```

```
example.kex:3:24: [KEXEP-0067]: Error, expected ']' after index, got )
  |
3 |   IO.printLine(scores[0)
  |                        ^
```

## Fixing it

```kex
main do
  let scores = [3, 5]
  IO.printLine(scores[0])
end
```

When the list may be too short, `scores.at(0)` answers an optional, and
`.or(0)` gives it a default.
