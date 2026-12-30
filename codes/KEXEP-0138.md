---
title: KEXEP-0138
---

The list of names after `only:` is missing its `]`.

```kex
using Math, only: [sqrt

main do
  IO.printLine(sqrt(16.0))
end
```

```
example.kex:3:1: [KEXEP-0138]: Error, expected ']' after using option list, got main [main]
  |
3 | main do
  | ^^^^
```

## Fixing it

```kex
using Math, only: [sqrt]

main do
  IO.printLine(sqrt(16.0))
end
```
