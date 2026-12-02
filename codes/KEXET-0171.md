---
title: KEXET-0171
---

`shout` lives in the `Loud` module, and `main` is outside it. A tag is looked
up like any other function, so from outside `Loud` it has to be named through
the module or brought in with `using`.

```kex
module Loud do
  let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase
end

main do
  IO.printLine(shout`hi`)
end
```

```
example.kex:6:16: [KEXET-0171]: Error, undefined tag: `shout`. `Loud.shout` is not imported here
  |
6 |   IO.printLine(shout`hi`)
  |                ^^^^^^^^^
```

## Fixing it

Put the module in front of the tag:

```kex
module Loud do
  let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase
end

main do
  IO.printLine(Loud.shout`hi`)
end
```

Or add `using Loud` above `main` and keep writing `` shout`hi` ``.
