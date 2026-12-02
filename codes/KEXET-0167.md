---
title: KEXET-0167
---

`Domestic` and `Abroad` both declare `shipping`, and `main` imports neither
module, so a bare `shipping(2)` does not say which one to call.

```kex
module Domestic do
  let shipping(kilos: Integer) -> Integer = 5 + kilos
end

module Abroad do
  let shipping(kilos: Integer) -> Integer = 20 + kilos * 3
end

main do
  IO.printLine(shipping(2))
end
```

```
example.kex:10:16: [KEXET-0167]: Error, undefined function: `shipping`. Not visible here: `Abroad.shipping`, `Domestic.shipping`
   |
10 |   IO.printLine(shipping(2))
   |                ^^^^^^^^^^^
```

## Fixing it

Import the one you call most, and name the other with its module:

```kex
module Domestic do
  let shipping(kilos: Integer) -> Integer = 5 + kilos
end

module Abroad do
  let shipping(kilos: Integer) -> Integer = 20 + kilos * 3
end

using Domestic

main do
  IO.printLine(shipping(2))
  IO.printLine(Abroad.shipping(2))
end
```

When the standard library also has a function of that name, but one that
does not take these arguments, the error is [KEXET-0475](../KEXET-0475/)
instead.
