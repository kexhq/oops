---
title: KEXEP-0004
---

Older versions of Kex could mark a whole module `foul`. Now each function
says for itself whether it has side effects.

```kex
foul module Greeter do
  foul greet(name: String) -> Void = IO.printLine("hello, ${name}")
end
```

```
example.kex:1:6: [KEXEP-0004]: Error, 'foul module' is no longer supported. Mark each effectful function 'foul' at its own definition instead
  |
1 | foul module Greeter do
  |      ^^^^^^
```

## Fixing it

Write `module` alone. `greet` has its own `foul` already, and a function
without side effects uses `let`:

```kex
module Greeter do
  foul greet(name: String) -> Void = IO.printLine("hello, ${name}")
end

main do
  Greeter.greet("Ada")
end
```
