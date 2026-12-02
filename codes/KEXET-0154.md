---
title: KEXET-0154
---

`Celsius` is a function in the `Units` module, and `main` is outside that
module. Because the name starts with a capital letter, `map(Celsius)` reads
it as a constructor or a type, and the only `Celsius` there is belongs to
`Units`.

```kex
module Units do
  let Celsius(fahrenheit: Float) -> Float = (fahrenheit - 32.0) * 5.0 / 9.0
end

main do
  IO.printLine([50.0, 68.0].map(Celsius))
end
```

```
example.kex:6:33: [KEXET-0154]: Error, undefined constructor or type: `Celsius`. `Units.Celsius` is not imported here
  |
6 |   IO.printLine([50.0, 68.0].map(Celsius))
  |                                 ^^^^^^^
```

## Fixing it

Give the function a lowercase name, and capture it from its module with `~`:

```kex
module Units do
  let celsius(fahrenheit: Float) -> Float = (fahrenheit - 32.0) * 5.0 / 9.0
end

main do
  IO.printLine([50.0, 68.0].map(~Units.celsius))
end
```

With the capital kept, `~Units.Celsius` does not parse.
