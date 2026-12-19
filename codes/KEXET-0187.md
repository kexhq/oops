---
title: KEXET-0187
---

The `make User` block declares `shout` with `:>`, which gives its type
but no body. Nothing in the program defines `shout`, so the call in `main`
would have nothing to run.

```kex
record User do
  name : String
end

make User do
  shout :> String -> String
  let greet -> String = "Hi, ${@name}"
end

main do
  let ada = User { name: "Ada" }
  IO.printLine(ada.shout(ada.greet))
end
```

```
example.kex:6:3: [KEXET-0187]: Error, `shout` is declared in this `make` block but never defined: give it a body in the block, `let shout(...) = ...`
  |
6 |   shout :> String -> String
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Define the function in the `make` block, with its types in the `let`:

```kex
record User do
  name : String
end

make User do
  let shout(text: String) -> String = "${@name}: ${text.upperCase}!"
  let greet -> String = "Hi, ${@name}"
end

main do
  let ada = User { name: "Ada" }
  IO.printLine(ada.shout(ada.greet))
end
```

A declaration with `:>` and no body only works in the standard library,
where the runtime supplies the function. Outside a `make` block, a
declaration with no definition is [KEXET-0528](../KEXET-0528/).
