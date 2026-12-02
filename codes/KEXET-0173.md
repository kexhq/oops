---
title: KEXET-0173
---

Both `Loud` and `Polite` declare a `shout`, and `main` imports neither, so
there is no single `shout` to pick. The list names every module that has one.

```kex
module Loud do
  let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase
end

module Polite do
  let shout(parts: [String], values: [Any]) -> String = "please, ${parts.first.or("")}"
end

main do
  IO.printLine(shout`hi`)
end
```

```
example.kex:10:16: [KEXET-0173]: Error, undefined tag: `shout`. Not visible here: `Loud.shout`, `Polite.shout`
   |
10 |   IO.printLine(shout`hi`)
   |                ^^^^^^^^^
```

With only one module declaring it, the error is
[KEXET-0171](../KEXET-0171/).

## Fixing it

Say which one you mean:

```kex
module Loud do
  let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase
end

module Polite do
  let shout(parts: [String], values: [Any]) -> String = "please, ${parts.first.or("")}"
end

main do
  IO.printLine(Polite.shout`hi`)
end
```

A `using Polite` above `main` works too, and then the bare `` shout`hi` `` is
`Polite`'s.
