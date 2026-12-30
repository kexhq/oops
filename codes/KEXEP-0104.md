---
title: KEXEP-0104
---

Every name in Kex has a value from the start, and that goes for a `var` too.
There is no empty variable to fill in later.

```kex
main do
  var count
  count = 1
  IO.printLine(count)
end
```

```
example.kex:2:12: [KEXEP-0104]: Error, expected '=' in var binding, got Newline
  |
2 |   var count
  |            ^
```

## Fixing it

Give it a first value:

```kex
main do
  var count = 0
  count = 1
  IO.printLine(count)
end
```

If the value never changes after that, use `let`.
