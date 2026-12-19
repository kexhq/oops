---
title: KEXET-0553
---

`starting` here takes the first entry as a parameter. Nothing calls
`starting` with arguments: it runs once in the new process, before any
message, and `Process.spawn` only passes it the initial state.

```kex
record Ledger do
  entries : [String] = []
end

serving Ledger do
  starting(first: String) do
    new.entries = [first]
  end

  slot count -> Integer = @entries.length
end

main do
  let ledger = Process.spawn(Ledger {})
  IO.printLine(ledger.count.or(0))
end
```

```
example.kex:6:3: [KEXET-0553]: Error, `starting` takes no parameters: it sees `this`, `new` and `self`
  |
6 |   starting(first: String) do
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Put what `starting` needs in the state you spawn the server with, and read
it there:

```kex
record Ledger do
  first   : String
  entries : [String] = []
end

serving Ledger do
  starting do
    new.entries = [@first]
  end

  slot count -> Integer = @entries.length
end

main do
  let ledger = Process.spawn(Ledger { first: "opening balance" })
  IO.printLine(ledger.count.or(0))
end
```
