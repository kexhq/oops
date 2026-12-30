---
title: KEXEP-0049
---

`[Integer]` is the type "a list of `Integer`". The `]` is missing.

```kex
let total(scores: [Integer) -> Integer = scores.sum
```

```
example.kex:1:27: [KEXEP-0049]: Error, expected ']' in list type, got )
  |
1 | let total(scores: [Integer) -> Integer = scores.sum
  |                           ^
```

## Fixing it

```kex
let total(scores: [Integer]) -> Integer = scores.sum

main do
  IO.printLine(total([3, 5]))
end
```
