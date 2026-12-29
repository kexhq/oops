---
title: KEXET-0611
---

When `Integer.parse` fails, `.try` returns the `Error` from `plusOne`. So `plusOne`
returns a Result, and its success has to be one too. The last line gives a
plain `Integer`, and Kex does not wrap it for you.

```kex
let plusOne(text: String) = Integer.parse(text).try + 1

main do
  IO.printLine(plusOne("4"))
end
```

```
example.kex:1:55: [KEXET-0611]: Error, `.try` can fail, so `plusOne` returns Result<Integer, NumberParseError.NumberParseError<Integer>>, but its body ends in Integer: write `Ok(...)` around it, or handle the failure with `trying` or a `rescue`
  |
1 | let plusOne(text: String) = Integer.parse(text).try + 1
  |                             ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

In a block, the same mistake is [KEXET-0612](../KEXET-0612/).

## Fixing it

Wrap the last value in `Ok`:

```kex
let plusOne(text: String) = Ok(Integer.parse(text).try + 1)

main do
  IO.printLine(plusOne("4"))
end
```

When the `.try` is on an Optional, wrap it in `Just`. When the body ends in
the `.try` itself, leave that `.try` out: the value is wrapped already.
