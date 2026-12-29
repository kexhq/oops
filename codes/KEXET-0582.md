---
title: KEXET-0582
---

The clauses of `addUp` take an empty list and a list of two. A list of one, or
of three, has no clause. The message shows a call that would find none.

```kex
addUp : [Integer] -> Integer
let addUp([]) = 0
let addUp([a, b]) = a + b

main do
  IO.printLine(addUp([1, 2]))
end
```

```
example.kex:2:1: [KEXET-0582]: Error, non-exhaustive clauses of `addUp`: no clause takes addUp([_])
  |
2 | let addUp([]) = 0
  | ^^^^^^^^^^^^^^^^^
```

A `match` that misses a case is [KEXET-0108](../KEXET-0108/).

## Fixing it

Write clauses that cover every list. `[first | rest]` takes any list with at
least one item:

```kex
addUp : [Integer] -> Integer
let addUp([]) = 0
let addUp([first | rest]) = first + addUp(rest)

main do
  IO.printLine(addUp([1, 2]))
end
```
