---
title: KEXET-0160
---

`start = 1` gives a new value to a variable called `start`, and `main` has
none. The only `start` is the one declared in `Counter`.

```kex
module Counter do
  let start = 0
end

main do
  start = 1
end
```

```
example.kex:6:3: [KEXET-0160]: Error, undefined variable: `start`. `Counter.start` is not imported here
  |
6 |   start = 1
  |   ^^^^^^^^^
```

Adding `using Counter` does not help. `Counter.start` is a value of the
module, not a variable, and the assignment then fails with
[KEXET-0158](../KEXET-0158/).

## Fixing it

Start a variable of your own from the module's value:

```kex
module Counter do
  let start = 0
end

main do
  var count = Counter.start
  count = count + 1
  IO.printLine(count)
end
```
