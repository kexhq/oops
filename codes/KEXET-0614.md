---
title: KEXET-0614
---

`...` puts the items of one list into another. `extra` is a single `Integer`,
so it has no items to add.

```kex
main do
  let extra = 3
  IO.printLine([1, 2, ...extra])
end
```

```
example.kex:3:26: [KEXET-0614]: Error, `...` in a list takes a list, got Integer
  |
3 |   IO.printLine([1, 2, ...extra])
  |                          ^^^^^
```

A range gives [KEXET-0615](../KEXET-0615/).

## Fixing it

To add one value, leave out the dots:

```kex
main do
  let extra = 3
  IO.printLine([1, 2, extra])
end
```

To add several, make `extra` a list:

```kex
main do
  let extra = [3, 4]
  IO.printLine([1, 2, ...extra])
end
```
