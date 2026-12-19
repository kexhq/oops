---
title: KEXET-0555
---

`~lost(target, 1)` is the message the watch delivers when `target` ends,
and it gives `lost` two arguments. The `lost` slot takes only one, the
server that went away.

```kex
record Watcher do
  gone : Integer = 0
end

serving Watcher do
  foul async slot follow(target: Server<Watcher>) do
    self.watch(target, ~lost(target, 1))
  end

  async slot lost(target: Server<Watcher>) do
    new.gone = @gone + 1
  end

  slot count -> Integer = @gone
end

main do
  let watcher = Process.spawn(Watcher {})
  let other = Process.spawn(Watcher {})
  watcher.follow(other)
  IO.printLine(watcher.count.or(0))
end
```

```
example.kex:7:24: [KEXET-0555]: Error, `~lost` is a message to this server, and `lost` does not take 2 arguments: give the slot's own, `~lost(...)`
  |
7 |     self.watch(target, ~lost(target, 1))
  |                        ^^^^^^^^^^^^^^^^
```

## Fixing it

Give the message exactly the arguments the slot declares:

```kex
record Watcher do
  gone : Integer = 0
end

serving Watcher do
  foul async slot follow(target: Server<Watcher>) do
    self.watch(target, ~lost(target))
  end

  async slot lost(target: Server<Watcher>) do
    new.gone = @gone + 1
  end

  slot count -> Integer = @gone
end

main do
  let watcher = Process.spawn(Watcher {})
  let other = Process.spawn(Watcher {})
  watcher.follow(other)
  IO.printLine(watcher.count.or(0))
end
```

If the slot really needs the extra value, add it to the slot's own
parameters instead.
