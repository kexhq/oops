---
title: KEXET-0543
---

`add` is an `async slot`: its sender does not wait, so nothing comes back
to it, and a result type has nobody to go to.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  async slot add(by: Integer) -> Integer do
    new.count = @count + by
    new.count
  end
end

main do
  let counter = Process.spawn(Counter {})
  counter.add(2)
end
```

```
example.kex:6:3: [KEXET-0543]: Error, an `async slot` answers nothing, so `add` has no result type (`-> Async` when it may stop the server): for an answer collected later, make it `slot add -> Integer` and call it in a `Task`
  |
6 |   async slot add(by: Integer) -> Integer do
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

If the sender wants the new count, make `add` a plain `slot`, which the
sender waits for:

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

If it does not, drop the result type, and the value with it. A sender that
wants the answer later, without waiting now, sends the plain `slot` from a
`Task`. Written as `-> Void`, the message asks you only to drop it. The one
result type an `async slot` may have is `-> Async`, when it may stop the
server ([KEXET-0544](../KEXET-0544/)).
