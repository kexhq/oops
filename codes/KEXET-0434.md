---
title: KEXET-0434
---

When `Integer.parse` fails, `.or` runs the block with the `ParseError`. The
block has to take it, even if it does not use it.

```kex
main do
  let count = Integer.parse("4x").or { 0 }
  IO.printLine(count)
end
```

```
example.kex:2:38: [KEXET-0434]: Error, `or` on a result computes its default from the error, with a block or function of one parameter, but this one takes 0. Pass a plain default of type Integer, or a block that takes the error
  |
2 |   let count = Integer.parse("4x").or { 0 }
  |                                      ^
```

On an optional it is the other way round: there is nothing to pass, and a
block that takes a parameter is [KEXET-0433](../KEXET-0433/).

## Fixing it

Take the error, and name it `_` if you do not need it:

```kex
main do
  let count = Integer.parse("4x").or { |_| 0 }
  IO.printLine(count)
end
```

Or pass the number itself, `.or(0)`.
