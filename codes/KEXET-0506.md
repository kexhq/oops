---
title: KEXET-0506
---

`sign` promises a `String`, and its body is an `if` with no `else`. When
`n` is not negative no branch runs, and there is nothing to return. Kex
does not fill the gap with a `None` or a default.

```kex
let sign(n: Integer) -> String do
  if n < 0
    "negative"
  end
end

main do
  IO.printLine(sign(-3))
end
```

```
example.kex:2:3: [KEXET-0506]: Error, `if` without `else` has no value; add an `else`
  |
1 | let sign(n: Integer) -> String do
  |                         ------ a value is expected because of this
2 |   if n < 0
  |   ^^^^^^^^ this has no value when the condition is false
```

An `if` on its own line that only prints or returns early is fine. The
error comes only where a value is needed, such as a result, a `let` or an
argument.

## Fixing it

Say what the other case gives:

```kex
let sign(n: Integer) -> String do
  if n < 0
    "negative"
  else
    "not negative"
  end
end

main do
  IO.printLine(sign(-3))
end
```

If there really may be no value, make that part of the type and write
`n < 0 then Just("negative") else None` with a `-> String?` result.
