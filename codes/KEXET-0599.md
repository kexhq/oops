---
title: KEXET-0599
---

A failing `.try` leaves the block it is in, and the failure becomes the
block's result. `each` ignores what its block returns, so nobody would hear
about the bad number.

```kex
main do
  ["1", "x"].each do |text|
    IO.printLine(Integer.parse(text).try)
  end
end
```

```
example.kex:3:41: [KEXET-0599]: Error, `.try` can fail, and the result of this block is thrown away, so the failure would be lost: handle it in the block with `trying`, a `rescue` or a `match`, or use a function that keeps what its block returns, such as `map` or `reduce`
  |
3 |     IO.printLine(Integer.parse(text).try)
  |                  ^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Deal with the failure inside the block:

```kex
main do
  ["1", "x"].each do |text|
    match Integer.parse(text) do
      Ok(n)    => IO.printLine(n)
      Error(_) => IO.printLine("not a number: ${text}")
    end
  end
end
```

To collect the failures instead, use `map`, which keeps every result:
`["1", "x"].map { |text| Integer.parse(text) }`.
