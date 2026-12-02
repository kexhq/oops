---
title: KEXET-0513
---

`Celsius` is a distinct type over `Float` with its own `label`. `show`
takes any `Labelled` and decides at run time which `label` to call. By
then the `Celsius` is only a `Float`, so its `label` would not be found.

```kex
distinct type Celsius = Float

trait Labelled do
  label :> String
end

make Celsius, implement: Labelled do
  let label = "${this.as(Float)} °C"
end

let show(value: Labelled) -> String = value.label

main do
  IO.printLine(show(21.5.as(Celsius)))
end
```

```
example.kex:14:28: [KEXET-0513]: Error, a `Celsius` can't be passed as a `Labelled`: at run time it is just a `Float`, so its own `Labelled` code would never be found. Pass it as a `Celsius`, or convert it first (`.as(Float)`)
   |
14 |   IO.printLine(show(21.5.as(Celsius)))
   |                     ^^^^^^^^^^^^^^^^
```

Storing it in a `let` typed `Labelled`, or in a `[Labelled]` list, is the
same error.

## Fixing it

Keep the value a `Celsius` where its `label` is called, so the checker
picks the right one:

```kex
distinct type Celsius = Float

trait Labelled do
  label :> String
end

make Celsius, implement: Labelled do
  let label = "${this.as(Float)} °C"
end

let show(value: Celsius) -> String = value.label

main do
  IO.printLine(show(21.5.as(Celsius)))
end
```

To keep `show` open to every `Labelled`, make `Celsius` a record with one
`Float` field instead of a distinct type.
