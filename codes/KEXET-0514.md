---
title: KEXET-0514
---

`text.kex` declares `module Text`, and `example.kex` uses it. Other files
see `Text` through its signatures, not through its bodies, so every
function it exports needs its types written. `shout` leaves `words`
untyped.

```kex
module Text

let shout(words) = words.upperCase
```

```kex
using Text

main do
  IO.printLine(shout("hello"))
end
```

Checking `example.kex` reports the error in `text.kex`:

```
text.kex:3:1: [KEXET-0514]: Error, `shout` is exported from `Text`, so other modules depend on its types: write the type of its parameter `words`, or put a signature line above it (`shout : ...`)
  |
3 | let shout(words) = words.upperCase
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

Typing only the parameter is not enough. With `words: String` and no
`-> String`, the same error asks for the type of its result.

## Fixing it

Write both types in `text.kex`:

```kex
module Text

let shout(words: String) -> String = words.upperCase
```

A signature line above the function works too:

```kex
module Text

shout : String -> String
let shout(words) = words.upperCase
```

Functions inside a `private do ... end` block are not exported, and can
stay untyped. A module written inside the program's own file is not
exported either.
