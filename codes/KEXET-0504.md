---
title: KEXET-0504
---

The `elif` in `describe` tests `n` itself, and `n` is an `Integer`. Kex
does not treat a number as true or false, so a condition has to be a
comparison or something else that gives a `Bool`.

```kex
let describe(n: Integer) -> String do
  if n < 0
    "negative"
  elif n
    "positive"
  else
    "zero"
  end
end

main do
  IO.printLine(describe(3))
end
```

```
example.kex:4:8: [KEXET-0504]: Error, elif condition must be Bool, got Integer
  |
4 |   elif n
  |        ^
```

The same mistake in the first branch, `if n`, is
[KEXET-0443](../KEXET-0443/).

## Fixing it

Write the comparison you mean:

```kex
let describe(n: Integer) -> String do
  if n < 0
    "negative"
  elif n > 0
    "positive"
  else
    "zero"
  end
end

main do
  IO.printLine(describe(3))
end
```
