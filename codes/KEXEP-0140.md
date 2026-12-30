---
title: KEXEP-0140
---

`only:` says which names to bring in, and `except:` says which to leave out.
Either one decides everything, so they cannot be used together.

```kex
using Math, only: [sqrt], except: [cbrt]
```

```
example.kex:1:41: [KEXEP-0140]: Error, 'only' and 'except' using options are mutually exclusive
  |
1 | using Math, only: [sqrt], except: [cbrt]
  |                                         ^
```

## Fixing it

Keep one. With `only:`, a name that is not listed is left out already:

```kex
using Math, only: [sqrt]

main do
  IO.printLine(sqrt(16.0))
end
```
