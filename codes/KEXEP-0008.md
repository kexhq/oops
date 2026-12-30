---
title: KEXEP-0008
---

A module holds declarations: functions, types, constants and other modules.
An `if` is something to run, and a module has no moment when it runs.

```kex
module Tools do
  if true
    IO.printLine("loading tools")
  end
end
```

```
example.kex:2:3: [KEXEP-0008]: Error, unexpected token in module body: if
  |
2 |   if true
  |   ^^
```

## Fixing it

Put the code in a function, and call it where it should run:

```kex
module Tools do
  foul announce -> Void = IO.printLine("loading tools")
end

main do
  Tools.announce
end
```
