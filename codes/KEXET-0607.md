---
title: KEXET-0607
---

`first` takes a tuple of two. The call passes a tuple of three, and `first`
has no clause for that, so the call could only fail.

```kex
let first((a, _)) = a

main do
  IO.printLine(first((1, 2, 3)))
end
```

```
example.kex:4:16: [KEXET-0607]: Error, no clause of `first` matches ((Integer, Integer, Integer)): this call always fails
  |
1 | let first((a, _)) = a
  | --------------------- `first` is declared here
 ...
4 |   IO.printLine(first((1, 2, 3)))
  |                ^^^^^^^^^^^^^^^^
```

## Fixing it

Pass what the function takes:

```kex
let first((a, _)) = a

main do
  IO.printLine(first((1, 2)))
end
```

Or add a clause for the other shape:

```kex
let first((a, _)) = a
let first((a, _, _)) = a

main do
  IO.printLine(first((1, 2, 3)))
end
```
