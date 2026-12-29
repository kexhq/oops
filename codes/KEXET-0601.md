---
title: KEXET-0601
---

In a `make` block, `This` is short for the type the block is for. `cheaper` is
outside any block, so `This` stands for nothing.

```kex
record Item do
  price : Integer
end

let cheaper(item: This) -> Integer = item.price - 1
```

```
example.kex:5:19: [KEXET-0601]: Error, `This` is the receiver's type, and `cheaper` has no receiver: it is not in a `make`, `trait` or `serving` block. Name the type
  |
5 | let cheaper(item: This) -> Integer = item.price - 1
  |                   ^^^^
```

## Fixing it

Write the name of the type:

```kex
record Item do
  price : Integer
end

let cheaper(item: Item) -> Integer = item.price - 1

main do
  IO.printLine(cheaper(Item { price: 5 }))
end
```

Or move the function into `make Item do ... end`, where the item is `this` and
its price is `@price`.
