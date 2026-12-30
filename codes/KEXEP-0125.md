---
title: KEXEP-0125
---

Each arm of a `match` starts with a pattern: a value, a name, a constructor or
`_`. This arm starts with the arrow.

```kex
main do
  let n = 3
  match n do
    0 => IO.printLine("zero")
    => IO.printLine("something else")
  end
end
```

```
example.kex:5:5: [KEXEP-0125]: Error, expected pattern
  |
5 |     => IO.printLine("something else")
  |     ^^
```

A `let` with no name, as in `let = 3`, gives the same error.

## Fixing it

`_` matches anything, so it is the pattern for "everything else":

```kex
main do
  let n = 3
  match n do
    0 => IO.printLine("zero")
    _ => IO.printLine("something else")
  end
end
```
