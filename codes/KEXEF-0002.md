---
title: KEXEF-0002
---

A tag is a function, and `logged` is a `foul` one: it prints every string it
tags. `banner` is a plain `let`, so it cannot use `logged` any more than it
could call `IO.printLine`.

```kex
foul logged(parts: [String], values: [Any]) -> String do
  let text = parts.first.or("")
  IO.printLine("log: ${text}")
  text
end

let banner -> String = logged`starting up`

main do
  IO.printLine(banner)
end
```

```
example.kex:7:24: [KEXEF-0002]: Error, cannot call foul tag 'logged' from pure context
  |
7 | let banner -> String = logged`starting up`
  |                        ^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Make `banner` foul as well:

```kex
foul logged(parts: [String], values: [Any]) -> String do
  let text = parts.first.or("")
  IO.printLine("log: ${text}")
  text
end

foul banner -> String = logged`starting up`

main do
  IO.printLine(banner)
end
```

If `banner` has to stay pure, give it a tag that does not print. A foul
function called the ordinary way is [KEXEF-0001](../KEXEF-0001/).
