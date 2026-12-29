---
title: KEXEP-0002
---

`:>` is the signature arrow for the functions of a `make` block. In a
`make Integer` block, `double :> Integer` would mean "takes the `Integer`
it is called on and gives an `Integer`". `double` here is a plain function
at the top level, where there is no type to call it on.

```kex
double :> Integer -> Integer
let double(n) = n * 2
```

```
example.kex:1:1: [KEXEP-0002]: Error, `:>` leaves out the receiver's type, and only a `make` or `trait` block says which type that is. Use `:` here, and write every parameter
  |
1 | double :> Integer -> Integer
  | ^^^^^^
```

## Fixing it

Use `:`:

```kex
double : Integer -> Integer
let double(n) = n * 2

main do
  IO.printLine(double(21))
end
```
