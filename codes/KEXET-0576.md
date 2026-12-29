---
title: KEXET-0576
---

`callSelf` passes `f` to itself. `f` would then be a function that takes a
function that takes a function, and so on: its type could never be written
down.

```kex
let callSelf(f) = f(f)
```

```
example.kex:1:19: [KEXET-0576]: Error, `f` is called with an argument whose type holds the type of `f` itself, so that type would never end: give `f` a function type, or pass it something else
  |
1 | let callSelf(f) = f(f)
  |                   ^^^^
```

## Fixing it

Pass the function something else, and give it a type:

```kex
let callTwice(f: Integer -> Integer, n: Integer) -> Integer = f(f(n))

main do
  IO.printLine(callTwice({ |n| n + 1 }, 5))
end
```

A function that needs to repeat itself can call itself by name.
