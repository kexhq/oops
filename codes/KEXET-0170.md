---
title: KEXET-0170
---

The tag is spelled `shuot`, and the function this file declares is `shout`.

```kex
let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase

main do
  IO.printLine(shuot`hi`)
end
```

```
example.kex:4:16: [KEXET-0170]: Error, undefined tag: `shuot`, did you mean `shout`?
  |
4 |   IO.printLine(shuot`hi`)
  |                ^^^^^^^^^
```

## Fixing it

```kex
let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase

main do
  IO.printLine(shout`hi`)
end
```

When nothing is close enough to guess, the error is
[KEXET-0169](../KEXET-0169/).
