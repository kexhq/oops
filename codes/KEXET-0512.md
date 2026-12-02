---
title: KEXET-0512
---

`UserId` is a distinct type over `Integer`. The checker keeps the two
apart, but a running program sees a plain integer either way. Inside
`describe`, a value of `UserId | Integer` could never say which of the two
it is.

```kex
distinct type UserId = Integer

let describe(id: UserId | Integer) -> String = "${id}"

main do
  IO.printLine(describe(7.as(UserId)))
  IO.printLine(describe(8))
end
```

```
example.kex:3:27: [KEXET-0512]: Error, `UserId` and `Integer` look the same at run time, so one union can't hold both: convert one first (`.as(Integer)`)
  |
3 | let describe(id: UserId | Integer) -> String = "${id}"
  |                  ^^^^^^^^^^^^^^^^
```

A union of `UserId` with a type that is not an integer underneath, such as
`UserId | String`, is fine.

## Fixing it

Take one of the two types, and convert the other before passing it:

```kex
distinct type UserId = Integer

let describe(id: Integer) -> String = "${id}"

main do
  IO.printLine(describe(7.as(UserId).as(Integer)))
  IO.printLine(describe(8))
end
```
