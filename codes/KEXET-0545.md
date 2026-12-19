---
title: KEXET-0545
---

`apply` has two clauses and a declaration above them, but the declaration
is written with `:>`, which declares a function in a `make`. A slot's is
written with `::>`.

```kex
type Command = Increment(Integer) | Current

record Tally do
  count : Integer = 0
end

serving Tally do
  apply :> Command -> Integer
  slot apply(Increment(by)) do
    new.count = @count + by
    new.count
  end
  slot apply(Current) -> Integer = @count
end

main do
  let tally = Process.spawn(Tally {})
  IO.printLine(tally.apply(Increment(5)).or(0))
end
```

```
example.kex:8:3: [KEXET-0545]: Error, slot `apply` is declared with `::>`, not `:>`
  |
8 |   apply :> Command -> Integer
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^
example.kex:9:3: [KEXET-0548]: Error, slot `apply` has several clauses: declare it once with `apply ::> ...`
  |
9 |   slot apply(Increment(by)) do
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Since `:>` does not declare a slot, `apply` also has no declaration at all,
which is [KEXET-0548](../KEXET-0548/). A declaration with `:` is refused
the same way.

## Fixing it

Write `::>`:

```kex
type Command = Increment(Integer) | Current

record Tally do
  count : Integer = 0
end

serving Tally do
  apply ::> Command -> Integer
  slot apply(Increment(by)) do
    new.count = @count + by
    new.count
  end
  slot apply(Current) = @count
end

main do
  let tally = Process.spawn(Tally {})
  IO.printLine(tally.apply(Increment(5)).or(0))
end
```

`::>` also implies the slot's own names, `new`, `self` and `sender`, which
`:>` does not have.
