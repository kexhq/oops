---
title: KEXEP-0041
---

The file ended inside the `make` block. "Eof" in the message is the end of the
file.

```kex
make Integer do
  let doubled -> Integer = this * 2
```

```
example.kex:2:36: [KEXEP-0041]: Error, expected 'end' to close make, got Eof
  |
2 |   let doubled -> Integer = this * 2
  |                                    ^
```

## Fixing it

Add the missing `end`:

```kex
make Integer do
  let doubled -> Integer = this * 2
end

main do
  IO.printLine(4.doubled)
end
```
