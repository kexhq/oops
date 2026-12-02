---
title: KEXET-0150
---

`English` and `French` both declare `greeting`, and `main` is in neither
module and brings in neither with `using`. A bare `greeting` there names
nothing.

```kex
module English do
  let greeting = "Hello"
end

module French do
  let greeting = "Bonjour"
end

main do
  IO.printLine(greeting)
end
```

```
example.kex:10:16: [KEXET-0150]: Error, undefined name: `greeting`. Not visible here: `English.greeting`, `French.greeting`
   |
10 |   IO.printLine(greeting)
   |                ^^^^^^^^
```

Written as a call, `greeting()`, the same mistake is
[KEXET-0167](../KEXET-0167/).

## Fixing it

Say which module's `greeting` you mean:

```kex
module English do
  let greeting = "Hello"
end

module French do
  let greeting = "Bonjour"
end

main do
  IO.printLine(French.greeting)
end
```

`using French` above `main` works too, and then the bare `greeting` is
French's.
