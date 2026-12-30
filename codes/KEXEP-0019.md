---
title: KEXEP-0019
---

The name of a record is a type name, and those start with a capital letter.

```kex
record user do
  name : String
end
```

```
example.kex:1:8: [KEXEP-0019]: Error, expected record name, got LowerIdent [user]
  |
1 | record user do
  |        ^^^^
```

## Fixing it

```kex
record User do
  name : String
end

main do
  IO.printLine(User { name: "Ada" })
end
```
