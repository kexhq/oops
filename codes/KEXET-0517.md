---
title: KEXET-0517
---

`Shape` is a trait. It says what a value can do, but there is no value
called `Shape`, so `describe(Shape)` has nothing to pass. `describe`
wants a value whose type implements `Shape`, like a `Square`.

```kex
trait Shape do
  area :> Float
end

record Square do
  side : Float
end

make Square, implement: Shape do
  let area = @side * @side
end

let describe(shape: Shape) -> String = "area ${shape.area}"

main do
  IO.printLine(describe(Shape))
end
```

```
example.kex:16:25: [KEXET-0517]: Error, `Shape` is a trait, not a value: to take any value that is a `Shape`, write `value: Shape`
   |
16 |   IO.printLine(describe(Shape))
   |                         ^^^^^
```

## Fixing it

Pass a value of a type that implements the trait:

```kex
trait Shape do
  area :> Float
end

record Square do
  side : Float
end

make Square, implement: Shape do
  let area = @side * @side
end

let describe(shape: Shape) -> String = "area ${shape.area}"

main do
  IO.printLine(describe(Square { side: 2.0 }))
end
```
