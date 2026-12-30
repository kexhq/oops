---
title: KEXEP-0030
---

The file ended inside the trait. "Eof" in the message is the end of the file.

```kex
trait Describable do
  label :> String
```

```
example.kex:2:18: [KEXEP-0030]: Error, expected 'end' to close trait, got Eof
  |
2 |   label :> String
  |                  ^
```

## Fixing it

Add the missing `end`:

```kex
trait Describable do
  label :> String
end
```
