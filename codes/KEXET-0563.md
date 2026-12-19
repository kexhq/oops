---
title: KEXET-0563
---

The block kept in `addPrice` adds to `total`, a `var` of `main`. A block
works on its own copy of `total`, and since `addPrice` is stored and then
passed to `each` later, nothing carries that copy back, and `total`
would be unchanged when it is printed.

```kex
main do
  var total = 0
  let addPrice = { |price| total = total + price }
  [3, 8, 5].each(addPrice)
  IO.printLine(total)
end
```

```
example.kex:3:28: [KEXET-0563]: Error, this assigns `total`, a `var` from outside the block, and the change would be lost: a block works on a copy of what it captures, and only one passed straight to a call by a statement of its own (`xs.each do ... end`, `let ys = xs.map do ... end`) carries it back out. Have the block return the new value instead
  |
3 |   let addPrice = { |price| total = total + price }
  |                            ^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Pass the block straight to `each`, in a statement of its own. Then the new
`total` comes back out:

```kex
main do
  var total = 0
  [3, 8, 5].each { |price| total = total + price }
  IO.printLine(total)
end
```

Often there is no need for a `var` at all: `let total = [3, 8, 5].sum`, or
a `reduce` whose block returns the new total.
