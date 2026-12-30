---
title: KEXEP-0009
---

The file ended inside `module Tools`. "Eof" in the message is the end of the
file.

```kex
module Tools do
  let double(n: Integer) -> Integer = n * 2
```

```
example.kex:2:44: [KEXEP-0009]: Error, expected 'end' to close module, got Eof
  |
2 |   let double(n: Integer) -> Integer = n * 2
  |                                            ^
```

If the module does have an `end`, a block inside it is missing one, and took
the module's.

## Fixing it

Add the missing `end`:

```kex
module Tools do
  let double(n: Integer) -> Integer = n * 2
end

main do
  IO.printLine(Tools.double(4))
end
```
