---
title: KEXEP-0005
---

The parser needed one particular thing here and found another. The message
names both. This list has no `]`, so the parser is still looking for one when
it reaches the next line.

```kex
main do
  let scores = [3, 5
  IO.printLine(scores)
end
```

```
example.kex:3:3: [KEXEP-0005]: Error, expected ']', got UpperIdent [IO]
  |
3 |   IO.printLine(scores)
  |   ^^
```

The mistake is often just before the place the message points at, as it is
here.

## Fixing it

Close the list:

```kex
main do
  let scores = [3, 5]
  IO.printLine(scores)
end
```

"expected a new line after the binding's value" is this error too. It often
means an operator from another language: Kex writes `&&` and `||` for `and` and
`or`, and `n > 2 then "a" else "b"` for `n > 2 ? "a" : "b"`.
