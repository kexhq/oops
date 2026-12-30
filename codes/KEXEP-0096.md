---
title: KEXEP-0096
---

The file ended inside the `loop`. "Eof" in the message is the end of the file.

```kex
main do
  loop do
    IO.printLine("once")
    break
```

```
example.kex:4:10: [KEXEP-0096]: Error, expected 'end' to close loop, got Eof
  |
4 |     break
  |          ^
```

## Fixing it

Each block needs its own `end`, here one for `loop` and one for `main`:

```kex
main do
  loop do
    IO.printLine("once")
    break
  end
end
```
