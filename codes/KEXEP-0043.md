---
title: KEXEP-0043
---

`let` in a `make` block declares a function, and a function's name comes next.
A name cannot be a number.

```kex
make Integer do
  let 5 = this * 5
end
```

```
example.kex:2:7: [KEXEP-0043]: Error, expected function name
  |
2 |   let 5 = this * 5
  |       ^
```

## Fixing it

Give the function a name:

```kex
make Integer do
  let timesFive -> Integer = this * 5
end

main do
  IO.printLine(4.timesFive)
end
```
