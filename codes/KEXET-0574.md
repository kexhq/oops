---
title: KEXET-0574
---

`Point.length(3, 4)` calls `length` on its first argument, which has to be
a `Point`. Here the coordinates are passed apart, so the first argument is
`3`, an `Integer`.

```kex
type Point = (Integer, Integer)

let length(point: Point) -> Integer do
  let (x, y) = point
  x.abs + y.abs
end

main do
  IO.printLine(Point.length(3, 4))
end
```

```
example.kex:9:29: [KEXET-0574]: Error, `Point.length` calls `length` on its first argument, which must be of type `Point` (`(Integer, Integer)`), but it is `Integer`
  |
9 |   IO.printLine(Point.length(3, 4))
  |                             ^
```

## Fixing it

Pass the point as one tuple:

```kex
type Point = (Integer, Integer)

let length(point: Point) -> Integer do
  let (x, y) = point
  x.abs + y.abs
end

main do
  IO.printLine(Point.length((3, 4)))
end
```

`(3, 4).length` is the same call.
