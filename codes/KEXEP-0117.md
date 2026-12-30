---
title: KEXEP-0117
---

`&.name` is short for a block that calls `name` on what it is given. The name
is missing.

```kex
main do
  IO.printLine(["ada", "bob"].map(&.))
end
```

```
example.kex:2:37: [KEXEP-0117]: Error, expected function name after '&.'
  |
2 |   IO.printLine(["ada", "bob"].map(&.))
  |                                     ^
```

## Fixing it

```kex
main do
  IO.printLine(["ada", "bob"].map(&.upperCase))
end
```
