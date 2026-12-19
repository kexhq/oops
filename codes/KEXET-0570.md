---
title: KEXET-0570
---

`map` wants a function, and `square` is passed by its bare name. A bare
name is always a call, and `square` cannot be called without its number.

```kex
let square(n: Integer) -> Integer = n * n

main do
  IO.printLine([1, 2, 3].map(square))
end
```

```
example.kex:4:30: [KEXET-0570]: Error, `square` takes 1 parameter, and a bare name is a call: write `~square` for the function itself, or `square(...)` to call it
  |
4 |   IO.printLine([1, 2, 3].map(square))
  |                              ^^^^^^
```

## Fixing it

Write `~square` to pass the function itself:

```kex
let square(n: Integer) -> Integer = n * n

main do
  IO.printLine([1, 2, 3].map(~square))
end
```

A block does the same: `[1, 2, 3].map { |n| square(n) }`.
