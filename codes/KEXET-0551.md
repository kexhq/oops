---
title: KEXET-0551
---

`add` reads `self.count`. In a `serving` block `self` is a `Server<Counter>`,
the handle of the running process, so it has no `count` field.

```kex
record Counter do
  count : Integer = 0
end

serving Counter do
  slot add(by: Integer) -> Integer do
    new.count = self.count + by
    new.count
  end
end

main do
  let counter = Process.spawn(Counter {})
  IO.printLine(counter.add(2).or(0))
end
```

```
example.kex:7:17: [KEXET-0551]: Error, `self` is the server's process, not its state: read the field as `@count`
  |
7 |     new.count = self.count + by
  |                 ^^^^
```

## Fixing it

Read the state the message arrived with through `@`:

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
