---
title: KEXET-0151
---

`lib/kitchen.kex` declares `portions` after the `Kitchen` module ends. It
belongs to that file, so `servings` can use it, but `using Kitchen` does not
bring it into `example.kex`.

`lib/kitchen.kex`:

```kex
module Kitchen do
  let servings(guests: Integer) -> Integer = portions() * guests
end

let portions() -> Integer = 2
```

`example.kex`:

```kex
using Kitchen

main do
  IO.printLine(servings(4))
  IO.printLine(portions)
end
```

```
example.kex:5:16: [KEXET-0151]: Error, undefined name: `portions`. kitchen.kex declares it outside its module, for itself
  |
5 |   IO.printLine(portions)
  |                ^^^^^^^^
```

## Fixing it

Move `portions` into the module. `example.kex` stays as it is:

```kex
module Kitchen do
  let servings(guests: Integer) -> Integer = portions() * guests
  let portions() -> Integer = 2
end
```

Called as `portions()`, the same mistake is [KEXET-0168](../KEXET-0168/).
