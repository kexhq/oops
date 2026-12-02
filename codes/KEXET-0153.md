---
title: KEXET-0153
---

`Total` starts with a capital letter, so it is read as a constructor or a
type, and there is neither by that name. The variable is `total`, in
lowercase.

```kex
main do
  let total = [3, 4, 5].sum
  IO.printLine(Total)
end
```

```
example.kex:3:16: [KEXET-0153]: Error, undefined constructor or type: `Total`, did you mean `total`?
  |
3 |   IO.printLine(Total)
  |                ^^^^^
```

## Fixing it

```kex
main do
  let total = [3, 4, 5].sum
  IO.printLine(total)
end
```

With nothing close by name, the error is [KEXET-0152](../KEXET-0152/).
