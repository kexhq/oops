---
title: KEXEP-0061
---

The types a `Map` holds go between `<` and `>`, and the `>` is missing.

```kex
let people(ages: Map<String, Integer) -> Integer = ages.count
```

```
example.kex:1:37: [KEXEP-0061]: Error, expected '>' after type arguments, got )
  |
1 | let people(ages: Map<String, Integer) -> Integer = ages.count
  |                                     ^
```

## Fixing it

```kex
let people(ages: Map<String, Integer>) -> Integer = ages.count

main do
  IO.printLine(people({ "ada": 36, "alan": 41 }))
end
```
