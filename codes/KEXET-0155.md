---
title: KEXET-0155
---

`Dollars` is a function in `Money`'s `private do ... end` block, so only
`Money` can use it. With its capital letter, `map(Dollars)` also reads it as
a constructor or a type.

```kex
module Money do
  let format(cents: Integer) -> String = "$${Dollars(cents)}"

  private do
    let Dollars(cents: Integer) -> Integer = cents / 100
  end
end

main do
  IO.printLine([250, 1200].map(Dollars))
end
```

```
example.kex:10:32: [KEXET-0155]: Error, undefined constructor or type: `Dollars`. `Money.Dollars` is private to `Money`
   |
10 |   IO.printLine([250, 1200].map(Dollars))
   |                                ^^^^^^^
```

## Fixing it

Use the public `format` instead, captured with `~`. The private helper can
keep its job under a lowercase name:

```kex
module Money do
  let format(cents: Integer) -> String = "$${dollars(cents)}"

  private do
    let dollars(cents: Integer) -> Integer = cents / 100
  end
end

main do
  IO.printLine([250, 1200].map(~Money.format))
end
```
