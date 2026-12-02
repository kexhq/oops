---
title: KEXET-0475
---

`main` imports neither `Digits` nor `Clock`, so their `reverse` functions
are out of reach. The standard library's `reverse` is in reach, but none
of its forms takes an `Integer` like `123`.

```kex
module Digits do
  let reverse(n: Integer) -> String = "${n}".reverse
end

module Clock do
  let reverse(minutes: Integer) -> Integer = 60 - minutes
end

main do
  IO.printLine(reverse(123))
end
```

```
example.kex:10:16: [KEXET-0475]: Error, undefined function: `reverse`. Not imported here: `Clock.reverse`, `Digits.reverse`
   |
10 |   IO.printLine(reverse(123))
   |                ^^^^^^^^^^^^
```

## Fixing it

Call it through its module:

```kex
module Digits do
  let reverse(n: Integer) -> String = "${n}".reverse
end

module Clock do
  let reverse(minutes: Integer) -> Integer = 60 - minutes
end

main do
  IO.printLine(Digits.reverse(123))
end
```

A `using Digits` above `main` also works, and keeps the call as
`reverse(123)`.
