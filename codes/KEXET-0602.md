---
title: KEXET-0602
---

In a `make` block, `@` before a pattern matches the value the function is
called on. `paid?` is a plain function at the top level: the order is an
ordinary argument, and there is no receiver to match.

```kex
type Order = Placed | Paid(Integer)

let paid?(@Paid(_)) = true
let paid?(@Placed) = false

main do
  IO.printLine(paid?(Paid(5)))
end
```

```
example.kex:3:11: [KEXET-0602]: Error, `@` matches the receiver, and there is none here: it exists only in a `make`, `trait` or `serving` block. Write the pattern without `@`
  |
3 | let paid?(@Paid(_)) = true
  |           ^^^^^^^^
example.kex:4:11: [KEXET-0602]: Error, `@` matches the receiver, and there is none here: it exists only in a `make`, `trait` or `serving` block. Write the pattern without `@`
  |
4 | let paid?(@Placed) = false
  |           ^^^^^^^
```

## Fixing it

Leave out the `@`:

```kex
type Order = Placed | Paid(Integer)

let paid?(Paid(_)) = true
let paid?(Placed) = false

main do
  IO.printLine(paid?(Paid(5)))
end
```

Inside `make Order do ... end`, the clauses can stay as they were.
