---
title: KEXEP-0023
---

A field is written `name : Type`, and the colon is missing here.

```kex
record User do
  name String
end
```

```
example.kex:2:8: [KEXEP-0023]: Error, expected ':' after field name, got UpperIdent [String]
  |
2 |   name String
  |        ^^^^^^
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
