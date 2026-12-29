---
title: KEXET-0525
---

`%` gives what is left after dividing one `Integer` by another. `7.5` is a
`Float`, so `%` does not take it.

```kex
main do
  let hours = 7.5
  IO.printLine(hours % 2)
end
```

```
example.kex:3:24: [KEXET-0525]: Error, `%` is the remainder of two Integers, got Float and Integer: a Float has none; turn it into an Integer first (`.round`, `.floor`)
  |
3 |   IO.printLine(hours % 2)
  |                ^^^^^^^^^
```

## Fixing it

Turn the `Float` into an `Integer` first. `floor` rounds down, and `round`
goes to the nearest:

```kex
main do
  let hours = 7.5
  IO.printLine(hours.floor % 2)
end
```
