---
title: KEXET-0507
---

`Labelled` says `label` gives a `String`. The `make` block for `Ticket`
writes its own `-> Integer` on `label`, and an annotation there cannot
change what the trait asked for. Code that holds a `Labelled` would still
expect a `String`.

```kex
trait Labelled do
  label :> String
end

record Ticket do
  number : Integer
end

make Ticket, implement: Labelled do
  let label -> Integer = @number
end

main do
  IO.printLine(Ticket { number: 42 }.label)
end
```

```
example.kex:10:16: [KEXET-0507]: Error, `label` is required to return String, but is declared to return Integer
   |
10 |   let label -> Integer = @number
   |                ^^^^^^^
```

Without the `-> Integer`, the same body is held to the trait's type and
fails as [KEXET-0126](../KEXET-0126/) instead.

## Fixing it

Return what the trait requires:

```kex
trait Labelled do
  label :> String
end

record Ticket do
  number : Integer
end

make Ticket, implement: Labelled do
  let label -> String = "Ticket ${@number}"
end

main do
  IO.printLine(Ticket { number: 42 }.label)
end
```

The `-> String` can also be left out, since `label` gets it from
`Labelled`.
