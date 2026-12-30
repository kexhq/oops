---
title: KEXEP-0166
---

In Kex the arguments of a call go in parentheses. `IO.printLine "hello"` would
be two things: a call with no arguments, and then a piece of text.

```kex
main do
  IO.printLine "hello"
end
```

```
example.kex:2:16: [KEXEP-0166]: Error, a call's arguments go in parentheses, `printLine(...)`: without them `printLine` takes none, and this starts an expression of its own
  |
2 |   IO.printLine "hello"
  |                ^^^^^^^
```

`puts "hello"`, from Ruby, gives this error too: Kex reads `puts` as the name
of a function.

## Fixing it

```kex
main do
  IO.printLine("hello")
end
```
