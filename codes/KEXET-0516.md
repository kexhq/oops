---
title: KEXET-0516
---

`is?` with a trait asks whether the value's type is one that a `make`
block claims the trait for. `Showable` is not claimed that way. Every
value can be shown, so there is no list of types to test against.

```kex
let describe(value: Any) -> String = value.is?(Showable) then "${value}" else "something"

main do
  IO.printLine(describe(3))
end
```

```
example.kex:1:47: [KEXET-0516]: Error, `is?(Showable)` can't be checked at run time, because a value can be `Showable` just by having the right functions: check for specific types instead, like `x.is?(Integer)`
  |
1 | let describe(value: Any) -> String = value.is?(Showable) then "${value}" else "something"
  |                                      ^^^^^^^^^^^^^^^^^^^
```

`Inspectable` gives the same error. A trait whose types are listed in
`make` blocks, such as `Discrete` or one the program declares, works with
`is?`.

## Fixing it

Here the test can go, since `"${value}"` works on any value:

```kex
let describe(value: Any) -> String = "${value}"

main do
  IO.printLine(describe(3))
end
```

When the question is about a kind of value, test for a type or a trait
that has implementors:

```kex
let describe(value: Any) -> String = value.is?(Discrete) then "step ${value}" else "${value}"

main do
  IO.printLine(describe(3))
  IO.printLine(describe(1.5))
end
```
