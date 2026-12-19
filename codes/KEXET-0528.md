---
title: KEXET-0528
---

`fib : Integer -> Integer` declares the type of a function called `fib`,
but no `let fib` follows it. The call in `main` would have nothing to run.

```kex
fib : Integer -> Integer

main do
  IO.printLine(fib(10))
end
```

```
example.kex:1:1: [KEXET-0528]: Error, `fib` is declared here but never defined: give it a body, `let fib(...) = ...`
  |
1 | fib : Integer -> Integer
  | ^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Write the definition under the declaration:

```kex
fib : Integer -> Integer
let fib(0) = 0
let fib(1) = 1
let fib(n) = fib(n - 1) + fib(n - 2)

main do
  IO.printLine(fib(10))
end
```

A declaration on its own line is for functions written as clauses, as
here. A function with one body takes its types in the `let` instead, with
no declaration: `let double(n: Integer) -> Integer = n * 2`.
