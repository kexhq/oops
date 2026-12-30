---
title: KEXEP-0093
---

The body of a `loop` is a block, and a block opens with `do`. "Newline" in the
message is the end of the line.

```kex
main do
  loop
    IO.printLine("once")
    break
  end
end
```

```
example.kex:2:7: [KEXEP-0093]: Error, expected 'do' after 'loop', got Newline
  |
2 |   loop
  |       ^
```

## Fixing it

```kex
main do
  loop do
    IO.printLine("once")
    break
  end
end
```
