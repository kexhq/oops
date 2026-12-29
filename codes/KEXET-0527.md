---
title: KEXET-0527
---

Both clauses of `label` take an `Integer`, so a call could reach either one.
The first answers a `String` and the second an `Integer`, and the caller
could not tell which it gets.

```kex
let label(0) -> String = "none"
let label(n: Integer) -> Integer = n

main do
  IO.printLine(label(3))
end
```

```
example.kex:2:36: [KEXET-0527]: Error, clause 2 of `label` returns Integer, but clause 1, which takes the same arguments, returns String: a call can reach either, so they must answer one type
  |
2 | let label(n: Integer) -> Integer = n
  |                                    ^
```

## Fixing it

Make every clause answer the same type:

```kex
let label(0) -> String = "none"
let label(n: Integer) -> String = "${n}"

main do
  IO.printLine(label(3))
end
```

Clauses that take different types are separate overloads, and each can answer
a type of its own.
