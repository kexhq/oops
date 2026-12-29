---
title: KEXET-0526
---

`Math` is a module, a place where functions live. It is not a value, so it
cannot be printed, passed to a function or given a name with `let`.

```kex
main do
  IO.printLine(Math)
end
```

```
example.kex:2:16: [KEXET-0526]: Error, `Math` is a module, not a value: call one of its functions, as in `Math.function(...)`, or describe it with `Math.module`
  |
2 |   IO.printLine(Math)
  |                ^^^^
```

## Fixing it

Use something from the module:

```kex
main do
  IO.printLine(Math.sqrt(16.0))
end
```

`Math.module` is a value: it describes the module, with its name and its
functions.
