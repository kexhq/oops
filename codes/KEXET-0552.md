---
title: KEXET-0552
---

`stopping` declares that it answers a `String`. `starting` and `stopping`
are not slots: the server runs them itself, when it starts and when it
stops, and no sender is waiting for a value from them.

```kex
record Ledger do
  entries : [String] = []
end

serving Ledger do
  async slot add(entry: String) do
    new.entries = @entries.push(entry)
  end

  slot close -> Reply<Integer> = Conclude(@entries.length)

  stopping(cause: StopCause) -> String do
    "closed with ${@entries.length} entries"
  end
end

main do
  let ledger = Process.spawn(Ledger {})
  ledger.add("coffee")
  IO.printLine(ledger.close.or(0))
end
```

```
example.kex:12:33: [KEXET-0552]: Error, `stopping` has no result type: it is not a message, so nothing receives its value
   |
12 |   stopping(cause: StopCause) -> String do
   |                                 ^^^^^^
```

## Fixing it

Drop the result type, and do with the value whatever it was for. Here it is
printed, which makes the hook `foul`:

```kex
record Ledger do
  entries : [String] = []
end

serving Ledger do
  async slot add(entry: String) do
    new.entries = @entries.push(entry)
  end

  slot close -> Reply<Integer> = Conclude(@entries.length)

  foul stopping(cause: StopCause) do
    IO.printLine("closed with ${@entries.length} entries")
  end
end

main do
  let ledger = Process.spawn(Ledger {})
  ledger.add("coffee")
  IO.printLine(ledger.close.or(0))
end
```

To answer a value as the server stops, return it from a slot with
`Conclude(value)`, as `close` does here.
