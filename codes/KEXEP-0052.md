---
title: KEXEP-0052
---

`{ name: String }` is the type of anything that has a `name`. The field and
its type need a colon between them.

```kex
let label(user: { name String }) -> String = user.name
```

```
example.kex:1:24: [KEXEP-0052]: Error, expected ':' after record type field, got UpperIdent [String]
  |
1 | let label(user: { name String }) -> String = user.name
  |                        ^^^^^^
```

## Fixing it

```kex
record User do
  name : String
end

let label(user: { name: String }) -> String = user.name

main do
  IO.printLine(label(User { name: "Ada" }))
end
```
