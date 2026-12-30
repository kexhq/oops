---
title: KEXEP-0135
---

`only:` is there twice. Each option can be given once.

```kex
using Math, only: [sqrt], only: [cbrt]
```

```
example.kex:1:33: [KEXEP-0135]: Error, duplicate 'only' using option
  |
1 | using Math, only: [sqrt], only: [cbrt]
  |                                 ^
```

## Fixing it

Put all the names in one list:

```kex
using Math, only: [sqrt, cbrt]

main do
  IO.printLine(sqrt(16.0) + cbrt(8.0))
end
```
