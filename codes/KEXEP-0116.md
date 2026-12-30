---
title: KEXEP-0116
---

`&.` is short for calling a function on each item, as in `&.upperCase`. An
operator such as `+` is captured with `~` instead.

```kex
main do
  IO.printLine([1, 2, 3].reduce(0, &.+))
end
```

```
example.kex:2:38: [KEXEP-0116]: Error, `&.+` is not valid: write `~(+)` to capture an operator
  |
2 |   IO.printLine([1, 2, 3].reduce(0, &.+))
  |                                      ^
```

`&+`, without the dot, is [KEXEP-0119](../KEXEP-0119/).

## Fixing it

Write the operator in parentheses after `~`:

```kex
main do
  IO.printLine([1, 2, 3].reduce(0, ~(+)))
end
```
