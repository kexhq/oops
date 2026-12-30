---
title: KEXEP-0022
---

A record lists its fields, each starting with a lowercase letter. `Name` looks
like a type.

```kex
record User do
  Name : String
end
```

```
example.kex:2:3: [KEXEP-0022]: Error, expected field name
  |
2 |   Name : String
  |   ^^^^
```

A `let` inside a record gives this error too, since a record holds only data.
So does a record without its `end`, at the first line after it.

## Fixing it

Write the name in lowercase:

```kex
record User do
  name : String
end

main do
  IO.printLine(User { name: "Ada" })
end
```

Functions for a record go in a `make User do ... end` block of their own.
