---
title: KEXET-0156
---

`Shop` and `Cart` each have a function called `Total`, and `main` is in
neither module. Starting with a capital letter, `Total` reads as a
constructor or a type, and neither module's function is in reach.

```kex
module Shop do
  let Total(prices: [Integer]) -> Integer = prices.sum
end

module Cart do
  let Total(prices: [Integer]) -> Integer = prices.sum + 5
end

main do
  IO.printLine([[3, 4], [10]].map(Total))
end
```

```
example.kex:10:35: [KEXET-0156]: Error, undefined constructor or type: `Total`. Not visible here: `Cart.Total`, `Shop.Total`
   |
10 |   IO.printLine([[3, 4], [10]].map(Total))
   |                                   ^^^^^
```

## Fixing it

Name the functions in lowercase, and capture the one you want with its
module:

```kex
module Shop do
  let total(prices: [Integer]) -> Integer = prices.sum
end

module Cart do
  let total(prices: [Integer]) -> Integer = prices.sum + 5
end

main do
  IO.printLine([[3, 4], [10]].map(~Cart.total))
end
```

With only one module declaring `Total`, the error is
[KEXET-0154](../KEXET-0154/).
