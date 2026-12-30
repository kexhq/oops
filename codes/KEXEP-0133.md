---
title: KEXEP-0133
---

After the comma, `using` expects one of its options: `only:`, `except:` or
`as:`. A list alone does not say what it is for.

```kex
using Math, [sqrt]
```

```
example.kex:1:13: [KEXEP-0133]: Error, expected using option, got [
  |
1 | using Math, [sqrt]
  |             ^
```

## Fixing it

Say what to do with the names. `only:` brings in these and no others:

```kex
using Math, only: [sqrt]

main do
  IO.printLine(sqrt(16.0))
end
```
