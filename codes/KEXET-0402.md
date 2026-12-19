---
title: KEXET-0402
---

`next` answers at once when a message is waiting, and otherwise keeps the
sender to answer later. Older Kex called that waiting sender `from`. The
name is `sender` now, so `from` is not defined.

```kex
record Inbox do
  messages : [String]         = []
  waiting  : [Sender<String>] = []
end

serving Inbox do
  slot next -> Reply<String> do
    match @messages do
      [first | rest] => do
        new.messages = rest
        Answer(first)
      end
      [] => do
        new.waiting = @waiting.push(from)
        Deferred
      end
    end
  end
end
```

```
example.kex:14:37: [KEXET-0402]: Error, `from` is gone: a slot declared `-> Reply<T>` has `sender`, the sender waiting for its answer
   |
14 |         new.waiting = @waiting.push(from)
   |                                     ^^^^
```

## Fixing it

Write `sender` instead:

```kex
record Inbox do
  messages : [String]         = []
  waiting  : [Sender<String>] = []
end

serving Inbox do
  slot next -> Reply<String> do
    match @messages do
      [first | rest] => do
        new.messages = rest
        Answer(first)
      end
      [] => do
        new.waiting = @waiting.push(sender)
        Deferred
      end
    end
  end
end
```

`sender` exists only in a slot declared `-> Reply<T>`. In any other slot
nobody can be answered later, and the slot's value is its answer; see
[KEXET-0539](../KEXET-0539/).
