---
title: KEXET-0609
---

Adding two `Integer`s is built into Kex, and the built-in `+` is the one that
runs. A `+` of your own for the same two types would never be called.

```kex
make Integer do
  let +(other: Integer) -> Integer = this * 10 + other
end

main do
  IO.printLine(1 + 2)
end
```

```
example.kex:2:3: [KEXET-0609]: Error, this `+` never runs: `Integer` + `Integer` is built in, and the built-in one answers
  |
2 |   let +(other: Integer) -> Integer = this * 10 + other
  |   ^^^
```

## Fixing it

Give the function a name:

```kex
make Integer do
  let append(digit: Integer) -> Integer = this * 10 + digit
end

main do
  IO.printLine(1.append(2))
end
```

An operator between an `Integer` and a type of your own is fine, since nothing
is built in for that.
