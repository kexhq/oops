---
title: KEXEP-0048
---

In a `make` block, a line that starts with a name is a signature: the name, a
`:` or `:>`, and a type. The arrow is missing here.

```kex
make Integer do
  multiply Integer -> Integer
  let multiply(n) = this * n
end
```

```
example.kex:2:12: [KEXEP-0048]: Error, expected ':' or ':>', got UpperIdent [Integer]
  |
2 |   multiply Integer -> Integer
  |            ^^^^^^^
```

`def multiply(n)` gives this error too, because Kex reads `def` as the name. A
function starts with `let`, or with `foul` when it has side effects.

## Fixing it

Write `:>`, which leaves out the value the function is called on:

```kex
make Integer do
  multiply :> Integer -> Integer
  let multiply(n) = this * n
end

main do
  IO.printLine(4.multiply(3))
end
```
