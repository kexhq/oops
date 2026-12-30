---
title: KEXEP-0014
---

The values of `Circle` are listed in parentheses, and the `)` is missing. The
parser reads on into `Square` before it notices.

```kex
type Shape = Circle(Float | Square(Float)
```

```
example.kex:1:35: [KEXEP-0014]: Error, expected ')' after variant args, got (
  |
1 | type Shape = Circle(Float | Square(Float)
  |                                   ^
```

## Fixing it

Close each constructor before the next `|`:

```kex
type Shape = Circle(Float) | Square(Float)

main do
  IO.printLine(Circle(2.0))
end
```
