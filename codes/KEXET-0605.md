---
title: KEXET-0605
---

The first clause of `open?` has an `@`, so it matches the door the function is
called on. The second has none, so its `_` stands for an argument in the
parentheses, and `door.open?` passes no argument.

```kex
type Door = Open | Closed

make Door do
  let open?(@Open) = true
  let open?(_) = false
end

main do
  IO.printLine(Closed.open?)
end
```

```
example.kex:5:13: [KEXET-0605]: Error, this pattern matches an argument of `open?`, where a clause beside it matches the receiver: write `@` before it, or `@_` as a parameter before it if it is an argument
  |
5 |   let open?(_) = false
  |             ^
```

## Fixing it

Put the `@` on every clause that matches the receiver:

```kex
type Door = Open | Closed

make Door do
  let open?(@Open) = true
  let open?(@_) = false
end

main do
  IO.printLine(Closed.open?)
end
```
