---
title: KEXEP-0142
---

The body of `main` is a block, and a block opens with `do`. "Newline" in the
message is the end of the line.

```kex
main
  IO.printLine("hello")
end
```

```
example.kex:1:5: [KEXEP-0142]: Error, expected 'do' after 'main', got Newline
  |
1 | main
  |     ^
```

## Fixing it

```kex
main do
  IO.printLine("hello")
end
```
