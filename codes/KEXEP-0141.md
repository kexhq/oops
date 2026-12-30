---
title: KEXEP-0141
---

`main(args)` receives what was typed after the program's name. The `)` is
missing.

```kex
main(args do
  IO.printLine(args.count)
end
```

```
example.kex:1:11: [KEXEP-0141]: Error, expected ')' after main parameters, got do [do]
  |
1 | main(args do
  |           ^^
```

## Fixing it

```kex
main(args) do
  IO.printLine(args.count)
end
```

Leave out `(args)` when the program does not use them.
