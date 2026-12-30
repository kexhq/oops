---
title: KEXEP-0065
---

A dot is followed by the name of a function, a field or a module. Nothing
follows this one.

```kex
main do
  IO.printLine("ada".)
end
```

```
example.kex:2:22: [KEXEP-0065]: Error, expected function or module name after '.'
  |
2 |   IO.printLine("ada".)
  |                      ^
```

## Fixing it

Finish the call, or remove the dot:

```kex
main do
  IO.printLine("ada".upperCase)
end
```
