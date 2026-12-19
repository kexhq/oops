---
title: KEXET-0186
---

`area` is written as clauses, one for each kind of `Shape`. There is a
clause for `Circle` and one for `Triangle`, but none for `Square`, so
`area(Square(2.0))` would have nothing to run.

```kex
type Shape = Circle(Float) | Square(Float) | Triangle(Float, Float)

area : Shape -> Float
let area(Circle(r)) = 3.14 * r * r
let area(Triangle(base, height)) = base * height / 2.0

main do
  IO.printLine(area(Square(2.0)))
end
```

```
example.kex:4:1: [KEXET-0186]: Error, non-exhaustive clauses of `area`: missing case(s) Square of Shape
  |
1 | type Shape = Circle(Float) | Square(Float) | Triangle(Float, Float)
  | ------------------------------------------------------------------- `Shape` is declared here
 ...
4 | let area(Circle(r)) = 3.14 * r * r
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Add a clause for each missing constructor:

```kex
type Shape = Circle(Float) | Square(Float) | Triangle(Float, Float)

area : Shape -> Float
let area(Circle(r)) = 3.14 * r * r
let area(Square(side)) = side * side
let area(Triangle(base, height)) = base * height / 2.0

main do
  IO.printLine(area(Square(2.0)))
end
```

A last clause with a catch-all pattern, `let area(_) = 0.0`, also covers
everything, but then a constructor added to `Shape` later is not reported.
A `match` with a missing arm is [KEXET-0107](../KEXET-0107/).
