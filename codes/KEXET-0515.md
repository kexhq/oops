---
title: KEXET-0515
---

`is?` is checked against a type written in the source. `typeName` is a
`String` that only holds a type's name when the program runs, and that is
too late for `is?`.

```kex
let matches?(value: Any, typeName: String) -> Bool = value.is?(typeName)

main do
  IO.printLine(matches?(3, "Integer"))
end
```

```
example.kex:1:64: [KEXET-0515]: Error, `is?` takes a type or trait name, like `x.is?(String)` or `x.is?(Discrete)`
  |
1 | let matches?(value: Any, typeName: String) -> Bool = value.is?(typeName)
  |                                                                ^^^^^^^^
```

A list type such as `value.is?([String])` is refused the same way. A
misspelled name like `is?(Strng)` is [KEXET-0145](../KEXET-0145/).

## Fixing it

Write the type itself, once for each question:

```kex
let number?(value: Any) -> Bool = value.is?(Integer)

main do
  IO.printLine(number?(3))
  IO.printLine(number?("3"))
end
```
