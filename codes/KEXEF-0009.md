---
title: KEXEF-0009
---

`~shown?` hands the function `shown?` to `all?`, which calls it on each
score. `shown?` prints, and a guard has to be pure, so it cannot pass a
`foul` function to something that may run it.

```kex
foul shown?(n: Integer) -> Bool do
  IO.printLine(n)
  n > 0
end

foul describe(scores: [Integer]) -> String do
  match scores do
    s when s.all?(~shown?) => "all positive"
    _ => "mixed"
  end
end

main do
  IO.printLine(describe([3, 4]))
end
```

```
example.kex:8:19: [KEXEF-0009]: Error, cannot capture foul function 'shown?' in a guard: what it is handed to may call it
  |
8 |     s when s.all?(~shown?) => "all positive"
  |                   ^^^^^^^
```

## Fixing it

Print the scores first, then test them with a pure block:

```kex
foul describe(scores: [Integer]) -> String do
  scores.each { |n| IO.printLine(n) }
  match scores do
    s when s.all? { |n| n > 0 } => "all positive"
    _ => "mixed"
  end
end

main do
  IO.printLine(describe([3, 4]))
end
```

Outside a guard, in a plain `let` function, the same capture is
[KEXEF-0003](../KEXEF-0003/).
