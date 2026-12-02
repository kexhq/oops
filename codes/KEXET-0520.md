---
title: KEXET-0520
---

`Point` is a record, and a record is built with braces around its fields.
`Point(x: 0, y: 0)` is written like a function call, and there is no
function called `Point`.

```kex
record Point do
  x : Integer
  y : Integer
end

main do
  let origin = Point(x: 0, y: 0)
  IO.printLine(origin.x)
end
```

```
example.kex:7:16: [KEXET-0520]: Error, `Point` is a record, not a function: build one by writing its fields in braces after the name
  |
7 |   let origin = Point(x: 0, y: 0)
  |                ^^^^^^^^^^^^^^^^^
```

## Fixing it

```kex
record Point do
  x : Integer
  y : Integer
end

main do
  let origin = Point { x: 0, y: 0 }
  IO.printLine(origin.x)
end
```

Parentheses are for the variants of a sum type, like `Node(value, left,
right)` in `type Tree = Empty | Node(Integer, Tree, Tree)`.
