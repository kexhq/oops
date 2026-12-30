---
title: KEXEP-0091
---

`timeout:` is a named option, so it has a colon. Without it, `5000` does not
belong to anything.

```kex
foul nextJob() do
  receive do
    job: String => IO.printLine("working on ${job}")
  after timeout 5000
    IO.printLine("no job came in")
  end
end
```

```
example.kex:4:17: [KEXEP-0091]: Error, expected ':' after 'timeout', got Integer [5000]
  |
4 |   after timeout 5000
  |                 ^^^^
```

An `after` with no `timeout` at all is [KEXEP-0090](../KEXEP-0090/).

## Fixing it

```kex
foul nextJob() do
  receive do
    job: String => IO.printLine("working on ${job}")
  after timeout: 5000
    IO.printLine("no job came in")
  end
end
```
