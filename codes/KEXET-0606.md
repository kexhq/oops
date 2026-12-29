---
title: KEXET-0606
---

`map` gives the block every item of the list. The block takes a tuple of two,
and the second item is a tuple of three, which does not fit.

```kex
main do
  let rows = [("Ada", 36), ("Bob", 41, "admin")]
  IO.printLine(rows.map { |(name, _)| name })
end
```

```
example.kex:3:28: [KEXET-0606]: Error, this block is also given values of type `(String, Integer, String)`, which its parameter, a tuple of 2, does not match: take the value by name and `match` on it
  |
3 |   IO.printLine(rows.map { |(name, _)| name })
  |                            ^^^^^^^^^
```

## Fixing it

Take each item by name and `match` on it, with a line for each shape:

```kex
main do
  let rows = [("Ada", 36), ("Bob", 41, "admin")]
  let names = rows.map do |row|
    match row do
      (name, _)    => name
      (name, _, _) => name
    end
  end
  IO.printLine(names)
end
```

It is simpler still to give every row the same shape. A record suits that
well.
