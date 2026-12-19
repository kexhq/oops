---
title: KEXET-0550
---

`double` sends `current` to its own server through `self` and waits for the
answer. A server handles one message at a time, and it is busy with
`double` until that returns, so `current` would never be answered.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current -> Integer = @count

  foul slot double -> Integer do
    let now = self.current.or(0)
    new.count = now * 2
    new.count
  end
end

main do
  let counter = Process.spawn(Counter { count: 3 })
  IO.printLine(counter.double.or(0))
end
```

```
example.kex:9:27: [KEXET-0550]: Error, `self.current` would wait for this server's own answer, which never comes while it handles this message: make `current` an `async slot`, or do the work in a `let` helper
  |
9 |     let now = self.current.or(0)
  |               ^^^^^^^^^^^^
```

## Fixing it

Read the state directly. Inside a slot, `@count` is already what `current`
would answer:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current -> Integer = @count

  slot double -> Integer do
    new.count = @count * 2
    new.count
  end
end

main do
  let counter = Process.spawn(Counter { count: 3 })
  IO.printLine(counter.double.or(0))
end
```

When several slots share some logic, put it in a `let` in the `serving`
block or in a `make Counter` block, and call it as a function. A slot may
still send its own `async slot`s through `self`, since nothing waits for
those.
