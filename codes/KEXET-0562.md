---
title: KEXET-0562
---

`priceOf` is a function written inside `main`, and it answers a result. The
`.try` on `prices.get(name)` would leave it with `None`, since `get` answers
an optional, and an `Integer or! String` cannot hold `None`.

```kex
main do
  let prices = { "tea": 3, "mug": 8 }
  let priceOf(name: String) -> Integer or! String do
    let price = prices.get(name).try
    Ok(price * 100)
  end
  IO.printLine(priceOf("tea").or(0))
end
```

```
example.kex:4:37: [KEXET-0562]: Error, `.try` on Integer? fails with `None`, and this block returns Result<Integer, String>, which cannot hold it: convert it first, or handle it with `trying` or a `rescue`
  |
4 |     let price = prices.get(name).try
  |                 ^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Give the missing price an error before the `.try`:

```kex
main do
  let prices = { "tea": 3, "mug": 8 }
  let priceOf(name: String) -> Integer or! String do
    let price = prices.get(name).to(Result, "no price for ${name}").try
    Ok(price * 100)
  end
  IO.printLine(priceOf("tea").or(0))
end
```

In a function at the top level the same mistake is
[KEXET-0561](../KEXET-0561/).
