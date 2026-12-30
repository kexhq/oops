---
title: KEXEP-0153
---

The name of the error goes between two bars, and the second is missing.

```kex
let port(text: String) -> Integer do
  return Integer.parse(text).try
rescue |error
  IO.inspect(error)
  return 80
end
```

```
example.kex:3:14: [KEXEP-0153]: Error, expected '|' after rescue parameter, got Newline
  |
3 | rescue |error
  |              ^
```

## Fixing it

```kex
let port(text: String) -> Integer do
  return Integer.parse(text).try
rescue |error|
  IO.inspect(error)
  return 80
end

main do
  IO.printLine(port("x"))
end
```
