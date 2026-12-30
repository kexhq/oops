---
title: KEXEP-0083
---

An arm like `n : Integer` matches any `Integer` and calls it `n`. Before the
colon there can only be a name or `_`, and `5` is a value.

```kex
let show(id: Integer | String) -> String do
  match id do
    5 : Integer => "five"
    n : Integer => "number ${n}"
    s : String  => s
  end
end
```

```
example.kex:3:7: [KEXEP-0083]: Error, a type alternative binds a name or `_`, as in `s : String =>`
  |
3 |     5 : Integer => "five"
  |       ^
```

## Fixing it

To match one value, write the value alone:

```kex
let show(id: Integer | String) -> String do
  match id do
    5           => "five"
    n : Integer => "number ${n}"
    s : String  => s
  end
end

main do
  IO.printLine(show(5))
end
```
