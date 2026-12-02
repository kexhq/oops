---
title: KEXET-0505
---

A `when` guard decides whether its arm runs, so it has to be a `Bool`.
`x % 2` is the remainder, an `Integer`, and Kex will not read `1` as true.

```kex
let describe(n: Integer) -> String do
  match n do
    x when x % 2 => "odd"
    _ => "even"
  end
end

main do
  IO.printLine(describe(3))
end
```

```
example.kex:3:16: [KEXET-0505]: Error, `when` guard must be Bool, got Integer
  |
3 |     x when x % 2 => "odd"
  |            ^^^^^
```

## Fixing it

Compare the remainder, or ask the number directly with `odd?`:

```kex
let describe(n: Integer) -> String do
  match n do
    x when x.odd? => "odd"
    _ => "even"
  end
end

main do
  IO.printLine(describe(3))
end
```
