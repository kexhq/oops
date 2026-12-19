---
title: KEXET-0546
---

`step ::> Command -> Integer` declares a slot named `step`, but the clauses
of `step` are `let` functions, not slots. `::>` is only for a slot.

```kex
type Command = Increment(Integer) | Current

record Tally do
  count : Integer = 0
end

serving Tally do
  step ::> Command -> Integer
  let step(Increment(by)) = @count + by
  let step(Current) = @count

  slot apply(command: Command) -> Integer do
    new.count = step(command)
    new.count
  end
end

main do
  let tally = Process.spawn(Tally {})
  IO.printLine(tally.apply(Increment(5)).or(0))
end
```

```
example.kex:8:3: [KEXET-0546]: Error, `step ::>` declares a slot, but `step` has no slot clauses: declare a function with `:>`
  |
8 |   step ::> Command -> Integer
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Declare a function with `:>`:

```kex
type Command = Increment(Integer) | Current

record Tally do
  count : Integer = 0
end

serving Tally do
  step :> Command -> Integer
  let step(Increment(by)) = @count + by
  let step(Current) = @count

  slot apply(command: Command) -> Integer do
    new.count = step(command)
    new.count
  end
end

main do
  let tally = Process.spawn(Tally {})
  IO.printLine(tally.apply(Increment(5)).or(0))
end
```

If `step` was meant to be a message to the server, keep `::>` and write its
clauses as `slot step(...)`. The same is reported for a `::>` declaration
whose slot is misspelled, or no longer exists.
