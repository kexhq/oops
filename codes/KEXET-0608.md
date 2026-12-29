---
title: KEXET-0608
---

Kex tries the clauses of a function from the top, and runs the first that
matches. Both clauses of `price` take any `Integer`, so the first one always
matches and the second is never reached.

```kex
let price(amount: Integer) -> Integer = amount * 2
let price(count: Integer) -> Integer = count * 3

main do
  IO.printLine(price(5))
end
```

```
example.kex:2:1: [KEXET-0608]: Error, this `price` never runs: the one on line 1 takes the same parameters, and whatever is passed for them
  |
2 | let price(count: Integer) -> Integer = count * 3
  | ^^^
```

## Fixing it

Delete the clause you do not want. If they are for different cases, say which
case the first one is for:

```kex
let price(0) -> Integer = 0
let price(count: Integer) -> Integer = count * 3

main do
  IO.printLine(price(5))
end
```
