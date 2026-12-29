---
title: KEXET-0569
---

`single` can build any container that is a `Monad`. The type of `boxed` asks
it for a `Set`, and `Set` does not implement `Monad`.

```kex
using Data.Set

let single(M is Monad => value: Integer) -> M<Integer> = M.wrap(value)

main do
  let boxed: Set<Integer> = single(1)
  IO.printLine(boxed)
end
```

```
example.kex:6:29: [KEXET-0569]: Error, `M` of `single` must be Monad, but this call makes it `Data.Set.Set`
  |
6 |   let boxed: Set<Integer> = single(1)
  |                             ^^^^^^^^^
```

When nothing says which type to build, the error is
[KEXET-0568](../KEXET-0568/).

## Fixing it

Ask for a type that does implement the trait, such as a list:

```kex
let single(M is Monad => value: Integer) -> M<Integer> = M.wrap(value)

main do
  let boxed: [Integer] = single(1)
  IO.printLine(boxed)
end
```
