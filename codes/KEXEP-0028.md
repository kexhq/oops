---
title: KEXEP-0028
---

What a trait asks for is written in a block, and a block opens with `do`.
"Newline" in the message is the end of the line.

```kex
trait Describable
  label :> String
end
```

```
example.kex:1:18: [KEXEP-0028]: Error, expected 'do' after trait name, got Newline
  |
1 | trait Describable
  |                  ^
```

## Fixing it

```kex
trait Describable do
  label :> String
end
```
