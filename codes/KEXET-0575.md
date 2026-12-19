---
title: KEXET-0575
---

`Point.length` without `~` is a call of `length`, through `Point`, with no
arguments. `length` needs the point it measures as its first argument, and
here it gets none.

```kex
type Point = (Integer, Integer)

let length(point: Point) -> Integer do
  let (x, y) = point
  x.abs + y.abs
end

main do
  let points: [Point] = [(3, 4), (-1, 2)]
  IO.printLine(points.map(Point.length))
end
```

```
example.kex:10:39: [KEXET-0575]: Error, `Point.length` calls `length` on its first argument, which must be of type `Point` (`(Integer, Integer)`), but it is given none
   |
10 |   IO.printLine(points.map(Point.length))
   |                           ^^^^^^^^^^^^
```

## Fixing it

To pass `length` to `map`, capture it with `~`:

```kex
type Point = (Integer, Integer)

let length(point: Point) -> Integer do
  let (x, y) = point
  x.abs + y.abs
end

main do
  let points: [Point] = [(3, 4), (-1, 2)]
  IO.printLine(points.map(~Point.length))
end
```

`~length` works too, and `points.map { |point| point.length }` is the same
with a block. When a bare function name is passed this way, the error is
[KEXET-0570](../KEXET-0570/).
