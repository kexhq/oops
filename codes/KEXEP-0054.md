---
title: KEXEP-0054
---

`{String: Integer}` is the type of a map from strings to integers. The `}` is
missing.

```kex
let people(ages: {String: Integer) -> Integer = ages.count
```

```
example.kex:1:34: [KEXEP-0054]: Error, expected '}' in map type, got )
  |
1 | let people(ages: {String: Integer) -> Integer = ages.count
  |                                  ^
```

## Fixing it

```kex
let people(ages: {String: Integer}) -> Integer = ages.count

main do
  IO.printLine(people({ "ada": 36, "alan": 41 }))
end
```

`Map<String, Integer>` is the same type written another way.
