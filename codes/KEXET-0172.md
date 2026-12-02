---
title: KEXET-0172
---

`shout` is in the `private do` block of `Loud`, so `using Loud` does not
bring it in. Only `yell` is public.

```kex
module Loud do
  let yell(parts: [String], values: [Any]) -> String = "${shout(parts, values)}!"

  private do
    let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase
  end
end

using Loud

main do
  IO.printLine(shout`hi`)
end
```

```
example.kex:12:16: [KEXET-0172]: Error, undefined tag: `shout`. `Loud.shout` is private to `Loud`
   |
12 |   IO.printLine(shout`hi`)
   |                ^^^^^^^^^
```

## Fixing it

Use the public tag:

```kex
module Loud do
  let yell(parts: [String], values: [Any]) -> String = "${shout(parts, values)}!"

  private do
    let shout(parts: [String], values: [Any]) -> String = parts.first.or("").upperCase
  end
end

using Loud

main do
  IO.printLine(yell`hi`)
end
```

If code outside `Loud` should use `shout`, move it out of the private block.
The same mistake with a plain call is [KEXET-0166](../KEXET-0166/).
