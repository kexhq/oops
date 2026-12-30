---
title: KEXEP-0018
---

A distinct type wraps one existing type, so that a `UserId` cannot be mixed up
with any other `Integer`. This one names two.

```kex
distinct type UserId = Integer | String
```

```
example.kex:1:40: [KEXEP-0018]: Error, a distinct type needs exactly one backing type after '='
  |
1 | distinct type UserId = Integer | String
  |                                        ^
```

## Fixing it

Pick one type to wrap:

```kex
distinct type UserId = Integer

main do
  let id = UserId(5)
  IO.printLine(id)
end
```

For a value that can be one of several things, write an ordinary type with a
constructor for each: `type UserId = Number(Integer) | Name(String)`.
