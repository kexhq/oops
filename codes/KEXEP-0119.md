---
title: KEXEP-0119
---

Older versions of Kex captured an operator with `&+`. Now `&` is only for
calling a function on each item, as in `&.upperCase`.

```kex
main do
  IO.printLine([1, 2, 3].reduce(0, &+))
end
```

```
example.kex:2:37: [KEXEP-0119]: Error, `&+` is no longer valid: write `~(+)` to capture an operator ('&' is receiver shorthand only, as in `&.size`)
  |
2 |   IO.printLine([1, 2, 3].reduce(0, &+))
  |                                     ^
```

`&.+`, with a dot, is [KEXEP-0116](../KEXEP-0116/).

## Fixing it

Write the operator in parentheses after `~`:

```kex
main do
  IO.printLine([1, 2, 3].reduce(0, ~(+)))
end
```
