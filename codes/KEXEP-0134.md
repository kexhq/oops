---
title: KEXEP-0134
---

The option is called `only:`, with a colon.

```kex
using Math, only [sqrt]
```

```
example.kex:1:18: [KEXEP-0134]: Error, expected ':' after using option, got [
  |
1 | using Math, only [sqrt]
  |                  ^
```

## Fixing it

```kex
using Math, only: [sqrt]

main do
  IO.printLine(sqrt(16.0))
end
```
