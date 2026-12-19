---
title: KEXET-0541
---

`reset` answers nothing, and its last expression is a new `Counter`: the
next state, as a slot used to return it. A slot now installs whatever `new`
holds when it ends, so this value would be thrown away and the count would
stay 5.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current -> Integer = @count

  async slot reset do
    New { count: 0 }
  end
end

main do
  let counter = Process.spawn(Counter { count: 5 })
  counter.reset
  IO.printLine(counter.current.or(-1))
end
```

```
example.kex:9:5: [KEXET-0541]: Error, a slot no longer returns its next state: assign it, `new = New { ... }`, and the slot installs `new` when it ends
  |
9 |     New { count: 0 }
  |     ^^^^^^^^^^^^^^^^
```

## Fixing it

Assign the next state to `new`:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current -> Integer = @count

  async slot reset do
    new = New { count: 0 }
  end
end

main do
  let counter = Process.spawn(Counter { count: 5 })
  counter.reset
  IO.printLine(counter.current.or(-1))
end
```

To change one field, assign only that one: `new.count = 0`. The same
applies to a `slot ... -> Void`, and to `starting`, which sets the initial
state through `new` too.
