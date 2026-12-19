---
title: KEXET-0540
---

`add` ends with a map of `new:` and `reply:`, the way a slot used to answer
with its next state and its reply at once. A slot's value is now only its
answer, and the next state is whatever `new` holds when the slot ends.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot add(by: Integer) -> Integer do
    new.count = @count + by
    { new, reply: new.count }
  end
end

main do
  let counter = Process.spawn(Counter {})
  IO.printLine(counter.add(2).or(0))
end
```

```
example.kex:8:5: [KEXET-0540]: Error, a map of `new:, reply:` is no longer how a slot answers: its value is the answer, `new` is installed as the next state when it ends, and `Conclude(value)` or `Done` stops the server
  |
8 |     { new, reply: new.count }
  |     ^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Assign `new` (here it already is), and end with the answer itself:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot add(by: Integer) -> Integer do
    new.count = @count + by
    new.count
  end
end

main do
  let counter = Process.spawn(Counter {})
  IO.printLine(counter.add(2).or(0))
end
```

A map with `stop:` used to stop the server. A slot that stops it now
declares `-> Reply<T>` and ends with `Conclude(value)`, which answers the
sender and then stops:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot close -> Reply<Integer> = Conclude(@count)
end

main do
  let counter = Process.spawn(Counter { count: 5 })
  IO.printLine(counter.close.or(0))
end
```

An `async slot` that stops it declares `-> Async` and ends with `Done`.
