---
title: KEXET-0539
---

`pass` keeps its sender in the state to answer once the gate opens, but it
is declared `-> String`: a slot that answers at once, with its value. Only a
slot that may answer later has a `sender` to keep.

```kex
record Gate do
  open?   : Bool             = false
  waiting : [Sender<String>] = []
end

serving Gate do
  slot pass -> String do
    new.waiting = @waiting.push(sender)
    "waiting"
  end
end

main do
  let gate = Process.spawn(Gate {})
  IO.printLine(gate.pass.or("gone"))
end
```

```
example.kex:8:33: [KEXET-0539]: Error, `sender` is defined only in a slot declared `-> Reply<T>`, which may answer later
  |
8 |     new.waiting = @waiting.push(sender)
  |                                 ^^^^^^
```

In an `async slot` the message adds that it has no `sender` at all, since
nobody waits for its answer. Writing `from`, the name `sender` used to
have, is [KEXET-0402](../KEXET-0402/).

## Fixing it

Declare `-> Reply<String>`, and say on every path whether the slot answers
now, `Answer(value)`, or later, `Deferred`. Answering a kept sender is an
effect, so the slot that does it is `foul`:

```kex
record Gate do
  open?   : Bool             = false
  waiting : [Sender<String>] = []
end

serving Gate do
  slot pass -> Reply<String> do
    return Answer("through") if @open?
    new.waiting = @waiting.push(sender)
    Deferred
  end

  foul async slot open do
    @waiting.each { |waiter| waiter.reply("through") }
    new.waiting = []
    new.open? = true
  end
end

main do
  let gate = Process.spawn(Gate {})
  let visitor = Task.start { gate.pass }
  gate.open
  IO.printLine(visitor.await(1000))
end
```

The sender still sees `String or! MessageError`: whether the slot answers
now or later does not change its call.
