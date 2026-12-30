---
title: KEXEP-0039
---

A `make` block declares functions. A call such as `IO.printLine(...)` has to be
inside one of them, because the block itself never runs.

```kex
make Integer do
  IO.printLine("numbers")
end
```

```
example.kex:2:3: [KEXEP-0039]: Error, unexpected token in make body: UpperIdent
  |
2 |   IO.printLine("numbers")
  |   ^^
```

## Fixing it

Put the call in a function:

```kex
make Integer do
  foul show -> Void = IO.printLine("number ${this}")
end

main do
  5.show
end
```
