---
title: KEXEP-0013
---

The `<` after `Box` opens a list of type parameters, and nothing closes it.

```kex
type Box<A = Empty | Full(A)
```

```
example.kex:1:12: [KEXEP-0013]: Error, expected '>' after type parameters, got =
  |
1 | type Box<A = Empty | Full(A)
  |            ^
```

## Fixing it

Add the `>`:

```kex
type Box<A> = Empty | Full(A)

main do
  let box: Box<Integer> = Full(3)
  IO.printLine(box)
end
```
