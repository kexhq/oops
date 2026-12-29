---
title: KEXET-0567
---

In a pattern, `low..high` on a number asks whether the number is between two
bounds, and the bounds have to be written out. A name in a pattern does not
read the parameter called `low`, so it cannot be a bound.

```kex
let inside?(n: Integer, low: Integer, high: Integer) -> Bool do
  match n do
    low..high => true
    _         => false
  end
end

main do
  IO.printLine(inside?(5, 1, 10))
end
```

```
example.kex:3:5: [KEXET-0567]: Error, a range pattern on `Integer` asks whether the value is within its bounds, so each bound is a literal, or `_` for no bound
  |
3 |     low..high => true
  |     ^^^
example.kex:3:10: [KEXET-0567]: Error, a range pattern on `Integer` asks whether the value is within its bounds, so each bound is a literal, or `_` for no bound
  |
3 |     low..high => true
  |          ^^^^
```

## Fixing it

Compare with the names in a condition instead:

```kex
let inside?(n: Integer, low: Integer, high: Integer) -> Bool = n >= low && n <= high

main do
  IO.printLine(inside?(5, 1, 10))
end
```

When the bounds never change, write them in the pattern: `1..10`. `_` leaves
one side open, as in `10.._`.
