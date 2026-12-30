---
title: KEXEP-0089
---

In a `match`, an arm can carry a condition with `when`. An arm of a `receive`
cannot.

```kex
foul nextNumber() do
  receive do
    n when n > 100 => IO.printLine("a big one")
    _              => IO.printLine("a small one")
  end
end
```

```
example.kex:3:48: [KEXEP-0089]: Error, 'when' guards are not supported on receive clauses; check the condition inside the clause body instead
  |
3 |     n when n > 100 => IO.printLine("a big one")
  |                                                ^
```

## Fixing it

Take the message first, and test it inside the arm:

```kex
foul nextNumber() do
  receive do
    n : Integer => IO.printLine(n > 100 then "a big one" else "a small one")
  end
end
```
