---
title: KEXET-0612
---

A failing `.try` ends the block with the failure, so this block returns a
Result. Its success is a plain `Integer`, and Kex does not wrap it for you.

```kex
main do
  let sums = ["1", "x"].map { |text| Integer.parse(text).try + 1 }
  IO.printLine(sums)
end
```

```
example.kex:2:64: [KEXET-0612]: Error, `.try` can fail, so this block returns Result<Integer, NumberParseError.NumberParseError<Integer>>, but it ends in Integer: write `Ok(...)` around it, or handle the failure with `trying` or a `rescue`
  |
2 |   let sums = ["1", "x"].map { |text| Integer.parse(text).try + 1 }
  |                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

In a function with a name, the same mistake is [KEXET-0611](../KEXET-0611/).

## Fixing it

Wrap the value in `Ok`:

```kex
main do
  let sums = ["1", "x"].map { |text| Ok(Integer.parse(text).try + 1) }
  IO.printLine(sums)
end
```

Or change the value inside the Result with `map`, and there is no `.try` to
handle:

```kex
main do
  let sums = ["1", "x"].map { |text| Integer.parse(text).map { |n| n + 1 } }
  IO.printLine(sums)
end
```
