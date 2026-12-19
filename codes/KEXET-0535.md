---
title: KEXET-0535
---

`Headers` lives in `Net.HTTP`, which is outside the prelude. With no
`using Net.HTTP` in the file, the bare `Headers` in `Headers.parse` names
nothing.

```kex
main do
  match Headers.parse("Accept: text/html") do
    Ok(headers) => IO.printLine(headers.get("accept").or("none"))
    Error(_) => IO.printLine("bad headers")
  end
end
```

```
example.kex:2:9: [KEXET-0535]: Error, undefined name: `Headers`. Did you mean `Net.HTTP.Headers`? Write that, or add `using Net.HTTP` to name it bare
  |
2 |   match Headers.parse("Accept: text/html") do
  |         ^^^^^^^
```

## Fixing it

Write the module in front of `Headers`:

```kex
main do
  match Net.HTTP.Headers.parse("Accept: text/html") do
    Ok(headers) => IO.printLine(headers.get("accept").or("none"))
    Error(_) => IO.printLine("bad headers")
  end
end
```

`using Net.HTTP` at the top of the file works too, and keeps `Headers`
bare. A name that several modules declare is [KEXET-0150](../KEXET-0150/)
instead.
