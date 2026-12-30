---
title: KEXEP-0163
---

A program starts at `main`, so there can be one in a file. The message says
where the first one is.

```kex
main do
  IO.printLine("first")
end

main do
  IO.printLine("second")
end
```

```
example.kex:5:1: [KEXEP-0163]: Error, a program has one `main`, and this file already has one at line 1: merge them
  |
5 | main do
  | ^^^^
```

## Fixing it

Put everything in one `main`:

```kex
main do
  IO.printLine("first")
  IO.printLine("second")
end
```
