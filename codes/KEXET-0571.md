---
title: KEXET-0571
---

`~` makes a function from a function's name, but `limit` is an `Integer`.
The intent here is a test that a number is at least `limit`, which is
`atLeast?` with `limit` as its first argument.

```kex
let atLeast?(limit: Integer, n: Integer) -> Bool = n >= limit

main do
  let limit = 10
  let bigEnough? = ~limit
  IO.printLine([4, 12, 7, 30].filter(bigEnough?))
end
```

```
example.kex:5:20: [KEXET-0571]: Error, `~limit` captures a function, but `limit` is a value of type `Integer`: to fix it as a function's first argument, write `~limit.function` or `~function(limit)`
  |
5 |   let bigEnough? = ~limit
  |                    ^^^^^^
```

## Fixing it

Name the function, and put `limit` before it to fix its first argument:

```kex
let atLeast?(limit: Integer, n: Integer) -> Bool = n >= limit

main do
  let limit = 10
  let bigEnough? = ~limit.atLeast?
  IO.printLine([4, 12, 7, 30].filter(bigEnough?))
end
```

`~atLeast?(limit)` is the same function.
