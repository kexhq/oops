---
title: KEXEP-0046
---

The comma after `n: Integer` says that another parameter follows, and there is
none.

```kex
let double(n: Integer,) -> Integer = n * 2
```

```
example.kex:1:23: [KEXEP-0046]: Error, expected parameter
  |
1 | let double(n: Integer,) -> Integer = n * 2
  |                       ^
```

## Fixing it

Remove the comma:

```kex
let double(n: Integer) -> Integer = n * 2

main do
  IO.printLine(double(4))
end
```
