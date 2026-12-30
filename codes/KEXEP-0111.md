---
title: KEXEP-0111
---

The names between the bars are the block's parameters. `2` is a value, not a
name, so it belongs in the calculation after them.

```kex
main do
  IO.printLine([1, 2, 3].map { |n, 2| n * 2 })
end
```

```
example.kex:2:36: [KEXEP-0111]: Error, expected param name, got Integer [2]
  |
2 |   IO.printLine([1, 2, 3].map { |n, 2| n * 2 })
  |                                    ^
```

## Fixing it

Keep only names between the bars:

```kex
main do
  IO.printLine([1, 2, 3].map { |n| n * 2 })
end
```
