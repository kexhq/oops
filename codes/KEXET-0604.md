---
title: KEXET-0604
---

`example.kex` has its own `total`, which takes one number. That hides the
`total` it imports from `Sums`, which takes two. The call passes two numbers,
and the function it reaches takes one.

`lib/sums.kex`:

```kex
module Sums do
  let total(a: Integer, b: Integer) -> Integer = a + b
end
```

`example.kex`:

```kex
using Sums

let total(a: Integer) -> Integer = a

main do
  IO.printLine(total(4, 1))
end
```

```
example.kex:6:16: [KEXET-0604]: Error, this program's own `total : Integer -> Integer` hides `Sums.total` and does not take these arguments. Write `Sums.total(...)` to call the imported function
  |
6 |   IO.printLine(total(4, 1))
  |                ^^^^^^^^^^^
```

## Fixing it

Say which module you mean. In `example.kex`:

```kex
using Sums

let total(a: Integer) -> Integer = a

main do
  IO.printLine(Sums.total(4, 1))
end
```

Or rename your own `total`, and the short name reaches the imported one again.
