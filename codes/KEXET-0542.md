---
title: KEXET-0542
---

`current` is a `slot`, so whoever sends it waits for an answer, but it does
not say what that answer is. A slot's result type is part of what it offers
its senders, so it is never inferred.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current = @count
end

main do
  let counter = Process.spawn(Counter { count: 5 })
  IO.printLine(counter.current.or(-1))
end
```

```
example.kex:6:3: [KEXET-0542]: Error, slot `current` must say what its sender gets: add `-> T` (`-> Void` when it answers nothing), or make it an `async slot` if its sender does not wait
  |
6 |   slot current = @count
  |   ^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Declare what the sender gets:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot current -> Integer = @count
end

main do
  let counter = Process.spawn(Counter { count: 5 })
  IO.printLine(counter.current.or(-1))
end
```

A slot whose sender should wait until the message is handled, without
getting a value back, declares `-> Void`. If the sender does not need to
wait at all, write `async slot` instead; it has no result type.
