---
title: KEXET-0529
---

`Comparable` as a parameter's type means "any type that can be compared", and
each parameter can be a different one. A call could pass a number for `a` and
a string for `b`, and `<` cannot compare those.

```kex
let before?(a: Comparable, b: Comparable) -> Bool = a < b

main do
  IO.printLine(before?(1, 2))
end
```

```
example.kex:1:57: [KEXET-0529]: Error, `<` needs both sides to be one type, but here they are Comparable and Comparable, and a value typed only as Comparable can be any type that implements it. Give both one type variable instead, as in `let f(A is Comparable => a: A, b: A)`
  |
1 | let before?(a: Comparable, b: Comparable) -> Bool = a < b
  |                                                     ^^^^^
```

## Fixing it

Name the type with a letter and use it for both. `T` can still be any
`Comparable`, but it is the same one on both sides:

```kex
let before?(T is Comparable => a: T, b: T) -> Bool = a < b

main do
  IO.printLine(before?(1, 2))
end
```
