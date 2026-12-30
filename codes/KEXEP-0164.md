---
title: KEXEP-0164
---

A file without a `main` runs its lines from the top. This file has a `main`, so
that is where the program starts, and the last line is outside it.

```kex
main do
  IO.printLine("first")
end

IO.printLine("second")
```

```
example.kex:5:1: [KEXEP-0164]: Error, this file has a `main` at line 1, so a statement at its top level is a second one: move it into `main`
  |
5 | IO.printLine("second")
  | ^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Move the line into `main`:

```kex
main do
  IO.printLine("first")
  IO.printLine("second")
end
```

Or remove `main do` and its `end`, and let the file run from the top.
