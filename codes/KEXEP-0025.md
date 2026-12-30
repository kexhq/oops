---
title: KEXEP-0025
---

The name of a trait starts with a capital letter, like the name of a type.

```kex
trait describable do
  label :> String
end
```

```
example.kex:1:7: [KEXEP-0025]: Error, expected trait name, got LowerIdent [describable]
  |
1 | trait describable do
  |       ^^^^^^^^^^^
```

## Fixing it

```kex
trait Describable do
  label :> String
end
```
