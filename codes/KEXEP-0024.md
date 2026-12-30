---
title: KEXEP-0024
---

In `User { ... }`, a field's name and its value have a colon between them.
Without one, the parser takes `name` for the whole field and expects the
record to end.

```kex
record User do
  name : String
end

main do
  let user = User { name "Ada" }
  IO.printLine(user)
end
```

```
example.kex:6:26: [KEXEP-0024]: Error, expected '}' to close record, got String [Ada]
  |
6 |   let user = User { name "Ada" }
  |                          ^^^^^
```

## Fixing it

```kex
record User do
  name : String
end

main do
  let user = User { name: "Ada" }
  IO.printLine(user)
end
```
