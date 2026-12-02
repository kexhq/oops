---
title: KEXET-0161
---

`step = 2` tries to change how far `Steps.advance` moves. But `step` is
private to `Steps`, and it is a fixed value, not a variable, so no code
outside the module can reach it or change it.

```kex
module Steps do
  let advance(n: Integer) -> Integer = n + step

  private do
    let step = 1
  end
end

main do
  step = 2
  IO.printLine(Steps.advance(10))
end
```

```
example.kex:10:3: [KEXET-0161]: Error, undefined variable: `step`. `Steps.step` is private to `Steps`
   |
10 |   step = 2
   |   ^^^^^^^^
```

## Fixing it

Let the caller pass the step, with the old value as the default:

```kex
module Steps do
  let advance(n: Integer, step: Integer = 1) -> Integer = n + step
end

main do
  IO.printLine(Steps.advance(10, step: 2))
end
```
