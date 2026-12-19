---
title: KEXET-0548
---

`signal` is written as two clauses, one for each `Signal`, with no
declaration above them. A slot with one body carries its types on its
`slot` line, but one with several clauses is declared once.

```kex
type Signal = Reset | Bump

record Tally do
  count : Integer = 0
end

serving Tally do
  async slot signal(Reset) do
    new = New { count: 0 }
  end
  async slot signal(Bump) do
    new.count = @count + 1
  end

  slot current -> Integer = @count
end

main do
  let tally = Process.spawn(Tally { count: 3 })
  IO.printLine(tally.current.or(0))
end
```

```
example.kex:8:3: [KEXET-0548]: Error, slot `signal` has several clauses: declare it once with `signal ::> ...`
  |
8 |   async slot signal(Reset) do
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Declare it above the clauses with `::>`. With no `->`, it declares an
`async slot`:

```kex
type Signal = Reset | Bump

record Tally do
  count : Integer = 0
end

serving Tally do
  signal ::> Signal
  async slot signal(Reset) do
    new = New { count: 0 }
  end
  async slot signal(Bump) do
    new.count = @count + 1
  end

  slot current -> Integer = @count
end

main do
  let tally = Process.spawn(Tally { count: 3 })
  tally.signal(Bump)
  IO.printLine(tally.current.or(0))
end
```

For a slot whose sender waits, add the result: `signal ::> Signal -> Integer`.
A declaration written with `:>` instead of `::>` is
[KEXET-0545](../KEXET-0545/).
