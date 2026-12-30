---
title: KEXEP-0053
---

The type `{ name: String }` is missing its `}`, so the parser finds the `)` of
the parameters first.

```kex
let label(user: { name: String) -> String = user.name
```

```
example.kex:1:31: [KEXEP-0053]: Error, expected '}' in record type, got )
  |
1 | let label(user: { name: String) -> String = user.name
  |                               ^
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
