---
title: KEXEP-0132
---

`only:` and `except:` take a list of names from the module. `"sqrt"` is a piece
of text, not a name.

```kex
using Math, only: ["sqrt"]
```

```
example.kex:1:20: [KEXEP-0132]: Error, expected name in using option list
  |
1 | using Math, only: ["sqrt"]
  |                    ^^^^^^
```

## Fixing it

Write the name without quotes:

```kex
using Math, only: [sqrt]

main do
  IO.printLine(sqrt(16.0))
end
```
