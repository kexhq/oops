---
title: KEXET-0554
---

`stopping` here asks for the entries as a second parameter. The server
calls `stopping` itself when it stops, and all it passes is why it stopped,
a `StopCause`. The state is already there to read through `@`.

```kex
record Ledger do
  entries : [String] = []
end

serving Ledger do
  async slot add(entry: String) do
    new.entries = @entries.push(entry)
  end

  slot close -> Reply<Integer> = Conclude(@entries.length)

  foul stopping(cause: StopCause, entries: [String]) do
    IO.printLine("closed with ${entries.length} entries")
  end
end

main do
  let ledger = Process.spawn(Ledger {})
  ledger.add("coffee")
  IO.printLine(ledger.close.or(0))
end
```

```
example.kex:12:3: [KEXET-0554]: Error, `stopping` takes no parameter, or the cause of the stop: `stopping(cause: StopCause)`
   |
12 |   foul stopping(cause: StopCause, entries: [String]) do
   |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Keep at most the cause, and read the rest from the state:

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

`stopping do`, with no parameter at all, is fine too when the cause does
not matter.
