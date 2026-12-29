---
title: KEXET-0566
---

The line `double : Integer -> Integer` is there twice. The second one adds
nothing, so it is probably left over from an edit.

```kex
double : Integer -> Integer
double : Integer -> Integer
let double(n) = n * 2

main do
  IO.printLine(double(4))
end
```

```
example.kex:2:1: [KEXET-0566]: Error, `double : Integer -> Integer` is declared twice in this scope: remove one, or give it another type to declare an overload
  |
2 | double : Integer -> Integer
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Delete one of them:

```kex
double : Integer -> Integer
let double(n) = n * 2

main do
  IO.printLine(double(4))
end
```

If the second line was meant for another type, write that type. Two
declarations with different types are two overloads.
