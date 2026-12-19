---
title: KEXET-0488
---

`squared` is in the `private do ... end` block of `make Point`. It is a
helper for `length`, and `main` cannot call it on a `Point`.

```kex
record Point do
  x : Float
  y : Float
end

make Point do
  let length -> Float = Math.sqrt(squared)

  private do
    let squared -> Float = @x * @x + @y * @y
  end
end

main do
  let p = Point { x: 3.0, y: 4.0 }
  IO.printLine(p.squared)
end
```

```
example.kex:16:16: [KEXET-0488]: Error, `squared` is private to `make Point`. It is only callable inside that block
   |
16 |   IO.printLine(p.squared)
   |                ^
```

## Fixing it

Call the public function that uses it:

```kex
record Point do
  x : Float
  y : Float
end

make Point do
  let length -> Float = Math.sqrt(squared)

  private do
    let squared -> Float = @x * @x + @y * @y
  end
end

main do
  let p = Point { x: 3.0, y: 4.0 }
  IO.printLine(p.length)
end
```

If `squared` should be part of what a `Point` offers, move it out of the
`private` block. A private function in a module rather than a `make` is
[KEXET-0476](../KEXET-0476/) when called from outside.
