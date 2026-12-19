---
title: KEXET-0549
---

`counter` here is a `Counter` value, a plain record, not a running server.
`add` is a slot of `serving Counter`: it runs only in a process holding a
`Counter`, as a message to that process, so a record value cannot answer it.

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
  let counter = Counter {}
  IO.printLine(counter.add(2))
end
```

```
example.kex:14:27: [KEXET-0549]: Error, `add` is a slot, a message to the running server, not a function of its state: call it on the `Server<Counter>`
   |
14 |   IO.printLine(counter.add(2))
   |                ^^^^^^^^^^^^^^
```

## Fixing it

Start a server with `Process.spawn` and send the slot to its handle. The
answer can fail if the process is gone, so finish it with `.or`:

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

If `add` is meant as plain logic on a `Counter` value, with no process,
write it as a `let` in a `make Counter` block instead, and call that from
the slot.
