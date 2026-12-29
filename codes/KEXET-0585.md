---
title: KEXET-0585
---

`let` gives a name to a value for the lines after it. It is a step, not a
value, so there is nothing here for `IO.printLine` to print.

```kex
main do
  IO.printLine(let total = 2 + 3)
end
```

```
example.kex:2:16: [KEXET-0585]: Error, `let` binds a name for the statements after it, and has no value to use here. Bind it in a statement of its own, then use `total`
  |
2 |   IO.printLine(let total = 2 + 3)
  |                ^^^^^^^^^^^^^^^^^
```

`var` gives the same error.

## Fixing it

Put the `let` on a line of its own:

```kex
main do
  let total = 2 + 3
  IO.printLine(total)
end
```
