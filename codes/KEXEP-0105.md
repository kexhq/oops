---
title: KEXEP-0105
---

What the new process runs is a block, and a block opens with `do`. "Newline" in
the message is the end of the line.

```kex
main do
  let worker = spawn
    IO.printLine("working")
  end
  Task.sleep(50)
end
```

```
example.kex:2:21: [KEXEP-0105]: Error, expected 'do' after 'spawn', got Newline
  |
2 |   let worker = spawn
  |                     ^
```

## Fixing it

```kex
main do
  let worker = spawn do
    IO.printLine("working")
  end
  Task.sleep(50)
end
```
