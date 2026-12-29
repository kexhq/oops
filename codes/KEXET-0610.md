---
title: KEXET-0610
---

A block can fail in one way only. `names.first.try` fails with `None`, an
Optional's failure. `Integer.parse(text).try` fails with an `Error`, a
Result's. No one type holds both.

```kex
main do
  let extras = [10]
  let sums = ["1", "x"].map { |text| Integer.parse(text).try + extras.first.try }
  IO.printLine(sums)
end
```

```
example.kex:3:62: [KEXET-0610]: Error, `.try` can fail, and this block mixes an Optional's `.try` with a Result's, so no one result holds both failures: convert one, as `opt.to(Result, error)`, or handle the failure with `trying` or a `rescue`
  |
3 |   let sums = ["1", "x"].map { |text| Integer.parse(text).try + extras.first.try }
  |                                      ^^^^^^^^^^^^^^^^^^^^^^^
```

In a function with a name, the same mistake is [KEXET-0141](../KEXET-0141/).

## Fixing it

Turn one into the other. `.to(Optional)` drops the reason and keeps only
whether it worked. The block then returns an Optional, so its last value is
wrapped in `Just`:

```kex
main do
  let extras = [10]
  let sums = ["1", "x"].map { |text| Just(Integer.parse(text).to(Optional).try + extras.first.try) }
  IO.printLine(sums)
end
```

If there is a sensible default, `.or` needs no `.try` at all:
`extras.first.or(0)`.
