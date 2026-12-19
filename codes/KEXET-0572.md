---
title: KEXET-0572
---

`add` takes two numbers, and `~add(subtotal, 8)` gives it both. A capture
leaves at least one argument open for later; this one leaves none, so it is
no function. Here the sum is wanted right away, so `~` is not needed.

```kex
let add(a: Integer, b: Integer) -> Integer = a + b

main do
  let subtotal = 40
  let total = ~add(subtotal, 8)
  IO.printLine(total)
end
```

```
example.kex:5:15: [KEXET-0572]: Error, `~add` is given every argument it takes, so it is no function: write the call without `~`, or leave an argument open with `_`
  |
5 |   let total = ~add(subtotal, 8)
  |               ^^^^^^^^^^^^^^^^^
```

## Fixing it

Call `add` without `~`:

```kex
let add(a: Integer, b: Integer) -> Integer = a + b

main do
  let subtotal = 40
  let total = add(subtotal, 8)
  IO.printLine(total)
end
```

If you want a function that adds 8 to whatever it is given, leave that
argument open with `_`: `~add(_, 8)`.
