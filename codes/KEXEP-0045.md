---
title: KEXEP-0045
---

The body of `double` opens with `do`, and the file ends before anything closes
it. "Eof" in the message is the end of the file.

```kex
let double(n: Integer) -> Integer do
  n * 2
```

```
example.kex:2:8: [KEXEP-0045]: Error, expected 'end' to close function, got Eof
  |
2 |   n * 2
  |        ^
```

## Fixing it

Add the missing `end`:

```kex
let double(n: Integer) -> Integer do
  n * 2
end

main do
  IO.printLine(double(4))
end
```

A body this short also fits on one line, with `=` and no `end`:
`let double(n: Integer) -> Integer = n * 2`.
