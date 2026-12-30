---
title: KEXEP-0051
---

The type lists `name` twice. A record has one value for each field, so the
second one could mean nothing new.

```kex
let label(user: { name: String, name: String }) -> String = user.name
```

```
example.kex:1:37: [KEXEP-0051]: Error, duplicate field `name` in record
  |
1 | let label(user: { name: String, name: String }) -> String = user.name
  |                                     ^
```

## Fixing it

Remove one, or rename it if it was meant to be another field:

```kex
record User do
  name : String
  city : String
end

let label(user: { name: String, city: String }) -> String = "${user.name}, ${user.city}"

main do
  IO.printLine(label(User { name: "Ada", city: "London" }))
end
```
