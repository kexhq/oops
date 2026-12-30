---
title: KEXEP-0152
---

The name between the bars is what the `rescue` calls the error. A name is
needed there, and `"bad"` is a piece of text.

```kex
let port(text: String) -> Integer do
  return Integer.parse(text).try
rescue |"bad"|
  return 80
end
```

```
example.kex:3:9: [KEXEP-0152]: Error, expected parameter name after '|' in rescue
  |
3 | rescue |"bad"|
  |         ^^^^^
```

## Fixing it

Write a name:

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

When the error does not matter, `rescue return 80` is enough.
