---
title: KEXET-0433
---

`.or` runs the block only when `first` is `None`, and then there is no name
to give it. A block on an optional takes no parameters, but this one asks
for `name`.

```kex
main do
  let first = ["ada", "alan"].first
  IO.printLine(first.or { |name| "nobody, not ${name}" })
end
```

```
example.kex:3:25: [KEXET-0433]: Error, `or` on an optional computes its default with a block or function of no parameters, but this one takes 1: there is no value to pass it. Pass a plain default of type String, or a block that takes none
  |
3 |   IO.printLine(first.or { |name| "nobody, not ${name}" })
  |                         ^
```

On a result the block gets the error instead, and leaving it out is
[KEXET-0434](../KEXET-0434/).

## Fixing it

Drop the parameter:

```kex
main do
  let first = ["ada", "alan"].first
  IO.printLine(first.or { "nobody" })
end
```

A plain default works too, `first.or("nobody")`.
