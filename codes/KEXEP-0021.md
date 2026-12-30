---
title: KEXEP-0021
---

The fields of a record are a block, and a block opens with `do`. "Newline" in
the message is the end of the line.

```kex
record User
  name : String
end
```

```
example.kex:1:12: [KEXEP-0021]: Error, expected 'do' after record name, got Newline
  |
1 | record User
  |            ^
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
