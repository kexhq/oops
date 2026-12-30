---
title: KEXEP-0136
---

`as:` gives the module another name in this file. It is still the name of a
module, so it starts with a capital letter.

```kex
using Math, as: maths
```

```
example.kex:1:17: [KEXEP-0136]: Error, expected alias name after 'as:', got LowerIdent [maths]
  |
1 | using Math, as: maths
  |                 ^^^^^
```

## Fixing it

```kex
using Math, as: Maths

main do
  IO.printLine(Maths.sqrt(16.0))
end
```
