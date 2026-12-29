---
title: KEXET-0532
---

`supports?` asks about a function the module has. `Geometry` has `square`,
and the call says `sqaure`.

```kex
module Geometry do
  let square(n: Integer) -> Integer = n * n
end

main do
  IO.printLine(Geometry.module.supports?(:sqaure))
end
```

```
example.kex:6:42: [KEXET-0532]: Error, Geometry has no function sqaure
  |
6 |   IO.printLine(Geometry.module.supports?(:sqaure))
  |                                          ^^^^^^^
```

A `private` function gives the same error, because code outside the module
cannot see it.

## Fixing it

Correct the name:

```kex
module Geometry do
  let square(n: Integer) -> Integer = n * n
end

main do
  IO.printLine(Geometry.module.supports?(:square))
end
```
