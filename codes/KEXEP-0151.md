---
title: KEXEP-0151
---

`~` captures a function by its name, to pass it to another function. `Just` is
a constructor, and `~` does not take those.

```kex
main do
  IO.printLine([1, 2].map(~Just))
end
```

```
example.kex:2:28: [KEXEP-0151]: Error, expected function name or operator after '~'
  |
2 |   IO.printLine([1, 2].map(~Just))
  |                            ^^^^
```

## Fixing it

Write a block that uses the constructor:

```kex
main do
  IO.printLine([1, 2].map { |n| Just(n) })
end
```

For a function, `~` and the name are enough: `words.map(~capitalize)`.
