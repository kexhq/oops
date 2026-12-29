---
title: KEXET-0586
---

Both parameters of `area` are called `side`. In the body, `side` could mean
either one.

```kex
let area(side: Integer, side: Integer) -> Integer = side * side

main do
  IO.printLine(area(2, 3))
end
```

```
example.kex:1:25: [KEXET-0586]: Error, `side` names two parameters here, so a use of it could mean either: give one another name, or `_` for one that is not used
  |
1 | let area(side: Integer, side: Integer) -> Integer = side * side
  |                         ^^^^
```

The parameters of a block follow the same rule.

## Fixing it

Give each its own name:

```kex
let area(width: Integer, height: Integer) -> Integer = width * height

main do
  IO.printLine(area(2, 3))
end
```

Name a parameter `_` when you do not use it. `_` can appear more than once.
