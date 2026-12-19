---
title: KEXET-0561
---

`port` answers a result, so a failing `.try` inside it leaves with an
`Error`. But `settings.get("port")` is an optional, and its failure is
`None`, which no `Integer or! ConfigError` can be. Nothing turns one into
the other on its own.

```kex
type ConfigError = MissingKey(String) | NotANumber(String)

let port(settings: Map<String, String>) -> Integer or! ConfigError do
  let text = settings.get("port").try
  match Integer.parse(text) do
    Ok(n) => Ok(n)
    Error(_) => Error(NotANumber(text))
  end
end

main do
  IO.printLine(port({ "port": "8080" }).or(80))
end
```

```
example.kex:4:38: [KEXET-0561]: Error, `.try` on String? fails with `None`, and `port` returns Result<Integer, ConfigError>, which cannot hold it: convert it first, or handle it with `trying` or a `rescue`
  |
4 |   let text = settings.get("port").try
  |              ^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Turn the optional into a result first, saying which error a missing key
is:

```kex
type ConfigError = MissingKey(String) | NotANumber(String)

let port(settings: Map<String, String>) -> Integer or! ConfigError do
  let text = settings.get("port").to(Result, MissingKey("port")).try
  match Integer.parse(text) do
    Ok(n) => Ok(n)
    Error(_) => Error(NotANumber(text))
  end
end

main do
  IO.printLine(port({ "port": "8080" }).or(80))
end
```

The other way round, a result's `.try` in a function that answers an
optional, is the same error; `.to(Optional)` converts it. A `rescue` at the
end of `port` also takes every failure, and then says what `port` answers.
