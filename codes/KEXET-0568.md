---
title: KEXET-0568
---

`single` puts a value in some container `M`, and the caller chooses which: a
list, an optional or another `Monad`. The arguments do not say, and neither
does `let boxed`, so nothing decides what to build.

```kex
let single(M is Monad => value: Integer) -> M<Integer> = M.wrap(value)

main do
  let boxed = single(1)
  IO.printLine(boxed)
end
```

```
example.kex:4:15: [KEXET-0568]: Error, cannot tell what `M` is in this call to `single`: no argument mentions it, so its result must be used where its type is known, as in `let xs: [Integer] = single(...)`
  |
4 |   let boxed = single(1)
  |               ^^^^^^^^^
```

## Fixing it

Write the type you want where the result is used:

```kex
let single(M is Monad => value: Integer) -> M<Integer> = M.wrap(value)

main do
  let boxed: [Integer] = single(1)
  IO.printLine(boxed)
end
```

Choosing a type that is not a `Monad` is [KEXET-0569](../KEXET-0569/).
