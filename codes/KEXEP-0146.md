---
title: KEXEP-0146
---

A `private do` block holds declarations that only the module can use. A call is
not a declaration, and there is no moment when it would run.

```kex
module Tools do
  private do
    IO.printLine("loading tools")
  end
end
```

```
example.kex:3:5: [KEXEP-0146]: Error, unexpected token in visibility block: UpperIdent
  |
3 |     IO.printLine("loading tools")
  |     ^^
```

Directly in the module, the same call is [KEXEP-0048](../KEXEP-0048/).

## Fixing it

Put the call in a function:

```kex
module Tools do
  foul start -> Void = announce

  private do
    foul announce -> Void = IO.printLine("loading tools")
  end
end

main do
  Tools.start
end
```
