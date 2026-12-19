---
title: KEXET-0547
---

The first clause of `signal` is an `async slot`, and the second is a plain
`slot`. One message cannot be both waited for and not, so the clauses of a
slot are all one or all the other.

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
  slot signal(Bump) do
    new.count = @count + 1
  end

  slot current -> Integer = @count
end

main do
  let tally = Process.spawn(Tally {})
  tally.signal(Bump)
  IO.printLine(tally.current.or(0))
end
```

```
example.kex:12:3: [KEXET-0547]: Error, the clauses of slot `signal` disagree: all of them are `slot`, or all `async slot`
   |
12 |   slot signal(Bump) do
   |   ^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Make every clause the same kind. Nothing here answers the sender, so make
them all `async slot`:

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
  let tally = Process.spawn(Tally {})
  tally.signal(Bump)
  IO.printLine(tally.current.or(0))
end
```

For a slot whose sender waits, write every clause as `slot`, and give the
declaration a result: `signal ::> Signal -> Void`.
