---
title: KEXEP-0154
---

The steps that can fail are a block, and a block opens with `do`. "Newline" in
the message is the end of the line.

```kex
main do
  let port = trying
    Integer.parse("x").try
  rescue
    _ => 80
  end
  IO.printLine(port)
end
```

```
example.kex:2:20: [KEXEP-0154]: Error, expected 'do' after 'trying', got Newline
  |
2 |   let port = trying
  |                    ^
```

## Fixing it

```kex
main do
  let port = trying do
    Integer.parse("x").try
  rescue
    _ => 80
  end
  IO.printLine(port)
end
```
