---
title: KEXET-0518
---

Each arm of the `match` in `size` has a `when` guard. Together the three
guards do cover every `Integer`, but Kex does not work out what the
guards add up to, so it treats a value that fails all of them as
possible. That value would match no arm.

```kex
let size(n: Integer) -> String = match n do
  x when x < 10 => "small"
  x when x < 100 => "medium"
  x when x >= 100 => "large"
end

main do
  IO.printLine(size(5))
end
```

```
example.kex:1:34: [KEXET-0518]: Error, every arm of this `match` has a `when` guard, so a value no guard accepts matches nothing: add an arm without a guard (`_ => ...`)
  |
1 | let size(n: Integer) -> String = match n do
  |                                  ^^^^^^^^^^
```

## Fixing it

Drop the guard on the last arm. It then takes whatever the others left:

```kex
let size(n: Integer) -> String = match n do
  x when x < 10 => "small"
  x when x < 100 => "medium"
  _ => "large"
end

main do
  IO.printLine(size(5))
end
```

Write `x => ...` instead of `_` when the last arm needs the value.
