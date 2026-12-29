---
title: KEXET-0613
---

`scale` has two clauses, and only the second gives `by` a default. For a call
like `scale(0)`, it is not clear whether the first clause should run or the
second one with `by` as `2`.

```kex
let scale(0, _) = 0
let scale(n: Integer, by: Integer = 2) = n * by

main do
  IO.printLine(scale(4, 3))
end
```

```
example.kex:2:37: [KEXET-0613]: Error, `by` cannot have a default here: `scale` has several clauses, and a call that leaves it out does not say which one it means. Write `scale` as one body with a `match` in it, or pass it in every call
  |
2 | let scale(n: Integer, by: Integer = 2) = n * by
  |                                     ^
```

## Fixing it

Write one body, and put the cases in a `match`. A function with one body can
have defaults:

```kex
let scale(n: Integer, by: Integer = 2) -> Integer do
  match n do
    0 => 0
    _ => n * by
  end
end

main do
  IO.printLine(scale(4))
end
```

Or remove the default, and pass both arguments in every call.
