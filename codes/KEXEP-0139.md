---
title: KEXEP-0139
---

`using` has the options `only:`, `except:` and `as:`. There is no `hiding:`.

```kex
using Math, hiding: [sqrt]
```

```
example.kex:1:21: [KEXEP-0139]: Error, unknown using option 'hiding'
  |
1 | using Math, hiding: [sqrt]
  |                     ^
```

## Fixing it

`except:` brings in everything but the names in the list:

```kex
using Math, except: [sqrt]

main do
  IO.printLine(cbrt(8.0))
end
```
