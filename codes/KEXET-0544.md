---
title: KEXET-0544
---

`finish` declares `-> Async` and ends with `Done`, to stop the server. That
is how an `async slot` stops it, but `finish` is a plain `slot`, whose
sender is waiting for an answer that `Done` does not give.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot finish -> Async = Done
end

main do
  let counter = Process.spawn(Counter {})
  counter.finish
end
```

```
example.kex:6:3: [KEXET-0544]: Error, `Async` is for an `async slot` that may stop the server: slot `finish` makes its sender wait, so it stops with `-> Reply<T>` and `Conclude(value)`
  |
6 |   slot finish -> Async = Done
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Declare `-> Reply<T>`, and end with `Conclude(value)`: the sender gets the
value, then the server stops:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot finish -> Reply<Integer> = Conclude(@count)
end

main do
  let counter = Process.spawn(Counter {})
  IO.printLine(counter.finish.or(-1))
end
```

If nobody needs to wait for the server to stop, make it an `async slot`,
which may keep `-> Async` and `Done`:

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  async slot finish -> Async = Done
end

main do
  let counter = Process.spawn(Counter {})
  counter.finish
end
```
