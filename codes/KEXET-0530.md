---
title: KEXET-0530
---

`.module` describes a module, so it goes after a module's name. `scores` is a
list.

```kex
main do
  let scores = [3, 5]
  IO.printLine(scores.module.name)
end
```

```
example.kex:3:29: [KEXET-0530]: Error, `.module` follows a module path, and `scores` names no module
  |
3 |   IO.printLine(scores.module.name)
  |                ^^^^^^^^^^^^^
```

A misspelled module name gives the same error.

## Fixing it

Write the name of the module:

```kex
main do
  IO.printLine(Math.module.name)
end
```
