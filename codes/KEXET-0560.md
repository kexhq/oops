---
title: KEXET-0560
---

`scan` on a `String` comes from `Regex`, a standard-library module outside
the prelude. `words` builds its pattern with `Regex.re`, written in full,
but the file has no `using Regex`, so the strings in it have no `scan`.

```kex
let words(text: String) -> Integer = match Regex.re("[a-z]+") do
  Ok(pattern) => text.scan(pattern).count
  Error(_) => 0
end

main do
  IO.printLine(words("tea and cake"))
end
```

```
example.kex:2:27: [KEXET-0560]: Error, undefined function `scan` for `String`. `Regex` adds it: add `using Regex` to call it
  |
2 |   Ok(pattern) => text.scan(pattern).count
  |                  ^^^^^^^^^^^^^^^^^^
```

## Fixing it

Add `using Regex`. Then the `re` tag is in reach too, and the pattern can be
a literal that is checked when the program is:

```kex
using Regex

let words(text: String) -> Integer = text.scan(re`[a-z]+`).count

main do
  IO.printLine(words("tea and cake"))
end
```
