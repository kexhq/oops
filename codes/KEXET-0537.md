---
title: KEXET-0537
---

`Square` is a constructor of `Shape`, and `main` writes it as
`Shape.Square`. A constructor is never written after its type's name: it is
bare, or after the module it is declared in.

```kex
type Shape = Circle(Float) | Square(Float)

let area(shape: Shape) -> Float = match shape do
  Circle(r) => 3.14 * r * r
  Square(side) => side * side
end

main do
  IO.printLine(area(Shape.Square(2.0)))
end
```

```
example.kex:9:33: [KEXET-0537]: Error, `Square` is a constructor of `Shape`, and a constructor is never written with its type: write `Square`
  |
9 |   IO.printLine(area(Shape.Square(2.0)))
  |                     ^^^^^^^^^^^^^^^^^
```

## Fixing it

Drop the type name:

```kex
type Shape = Circle(Float) | Square(Float)

let area(shape: Shape) -> Float = match shape do
  Circle(r) => 3.14 * r * r
  Square(side) => side * side
end

main do
  IO.printLine(area(Square(2.0)))
end
```

A constructor declared in a module is written with the module instead:
`Geo.Square(2.0)` for a `type Area = Square(Float) | Empty` inside
`module Geo`. The same goes for a pattern: `Shape.Square(side) =>` gives
this error too.
