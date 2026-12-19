---
title: KEXET-0533
---

`total` holds the `Integer` that `sum` returned, not a function. Writing
`total()` asks to call it, and an `Integer` cannot be called.

```kex
main do
  let total = [3, 4, 5].sum
  IO.printLine("total: ${total()}")
end
```

```
example.kex:3:26: [KEXET-0533]: Error, `total` is Integer, not a function, so it cannot be called: drop the parentheses to use the value
  |
3 |   IO.printLine("total: ${total()}")
  |                          ^^^^^^^
```

## Fixing it

Drop the parentheses:

```kex
main do
  let total = [3, 4, 5].sum
  IO.printLine("total: ${total}")
end
```

To keep something you can call later, store a block instead:
`let total = { [3, 4, 5].sum }`, and then `total()` works.
