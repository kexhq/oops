---
title: KEXET-0169
---

A name written right before a backtick string is a tag. `` shout`hi` `` is
the call `shout(["hi"], [])`, so it needs a function called `shout`, and
there is none.

```kex
main do
  IO.printLine(shout`hi`)
end
```

```
example.kex:2:16: [KEXET-0169]: Error, undefined tag: `shout`
  |
2 |   IO.printLine(shout`hi`)
  |                ^^^^^^^^^
```

## Fixing it

Write `shout`. A tag takes the string parts and the interpolated values:

```kex
let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase

main do
  IO.printLine(shout`hi`)
end
```

Calling a function that does not exist the usual way is
[KEXET-0163](../KEXET-0163/).
