---
title: KEXEP-0086
---

The arms of a `receive` are a block, and a block opens with `do`. "Newline" in
the message is the end of the line.

```kex
foul nextJob() do
  receive
    job: String => IO.printLine("working on ${job}")
  end
end
```

```
example.kex:2:10: [KEXEP-0086]: Error, expected 'do' after receive, got Newline
  |
2 |   receive
  |          ^
```

## Fixing it

```kex
foul nextJob() do
  receive do
    job: String => IO.printLine("working on ${job}")
  end
end
```
