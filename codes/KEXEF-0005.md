---
title: KEXEF-0005
---

A guard runs while `match` is still choosing an arm, so it has to be pure,
even inside a `foul` function like `size`. `confirm?` prints, so it cannot
be called after `when`.

```kex
foul confirm?(n: Integer) -> Bool do
  IO.printLine("checking ${n}")
  n > 10
end

foul size(n: Integer) -> String do
  match n do
    n when confirm?(n) => "big"
    _ => "small"
  end
end

main do
  IO.printLine(size(12))
end
```

```
example.kex:8:12: [KEXEF-0005]: Error, cannot call foul function 'confirm?' in a guard
  |
8 |     n when confirm?(n) => "big"
  |            ^^^^^^^^^^^
```

## Fixing it

Call `confirm?` before the `match`, and test its answer in the guard:

```kex
foul confirm?(n: Integer) -> Bool do
  IO.printLine("checking ${n}")
  n > 10
end

foul size(n: Integer) -> String do
  let big = confirm?(n)
  match n do
    _ when big => "big"
    _ => "small"
  end
end

main do
  IO.printLine(size(12))
end
```

`IO.inspect` is allowed in a guard, so you can still look at a value there
while debugging.
