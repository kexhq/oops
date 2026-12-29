---
title: KEXET-0615
---

`...` puts the items of one list into another. `1..3` is a `Range`, which
knows where it starts and ends, but is not a list.

```kex
main do
  IO.printLine([0, ...(1..3)])
end
```

```
example.kex:2:24: [KEXET-0615]: Error, `...` in a list takes a list, got Range<Integer>. Write `.items` after the range for the list of its values, as in `[...(1..3).items]`
  |
2 |   IO.printLine([0, ...(1..3)])
  |                       ^^^^^^
```

Anything else that is not a list gives [KEXET-0614](../KEXET-0614/).

## Fixing it

Ask the range for its values with `.items`:

```kex
main do
  IO.printLine([0, ...(1..3).items])
end
```
