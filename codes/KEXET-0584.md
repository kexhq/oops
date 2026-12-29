---
title: KEXET-0584
---

The right side of `&&` runs only when the left side is true. The assignment
to `total` is on the right, so `total` would change on some runs and not on
others, in the middle of an expression.

```kex
main do
  var total = 0
  let started = total == 0 && (total = 1) > 0
  IO.printLine("${started} ${total}")
end
```

```
example.kex:3:32: [KEXET-0584]: Error, this assigns `total` on the right of `&&`, which may not run, so whether `total` changes would depend on what runs before it. Assign in a statement of its own, or use `if` for one that depends on a condition
  |
3 |   let started = total == 0 && (total = 1) > 0
  |                               ^^^^^^^^^^^
```

The right side of `||` and the branches of `then ... else` are refused for the
same reason.

## Fixing it

Use `if` for an assignment that depends on a condition:

```kex
main do
  var total = 0
  let started = total == 0
  if started
    total = 1
  end
  IO.printLine("${started} ${total}")
end
```
