---
title: KEXEP-0165
---

`using Math do ... end` brings in names for the code in its body, and runs that
code. A module only declares things, so it has nowhere to run it.

```kex
module Tools do
  using Math do
    IO.printLine(sqrt(16.0))
  end
end
```

```
example.kex:2:3: [KEXEP-0165]: Error, a module holds declarations, so its `using` cannot have a body that runs: write `using Math` alone, or move the body into a function
  |
2 |   using Math do
  |   ^^^^^^^^^^^^^
```

## Fixing it

Write `using` alone, and put the code in a function:

```kex
module Tools do
  using Math

  foul show -> Void = IO.printLine(sqrt(16.0))
end

main do
  Tools.show
end
```
