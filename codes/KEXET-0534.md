---
title: KEXET-0534
---

`Queue` is a type of `Data.Queue`, a standard-library module outside the
prelude. Nothing in this file brings that module in, so the bare `Queue` in
the return type of `line` names nothing here, even though the body spells
the constructor out in full.

```kex
let line -> Queue<String> = Data.Queue.Queue.from(["Ada", "Grace"])

main do
  IO.printLine("waiting: ${line}")
end
```

```
example.kex:1:13: [KEXET-0534]: Error, undefined constructor or type: `Queue`. Did you mean `Data.Queue.Queue`? Write that, or add `using Data.Queue` to name it bare
  |
1 | let line -> Queue<String> = Data.Queue.Queue.from(["Ada", "Grace"])
  |             ^^^^^^^^^^^^^
```

## Fixing it

Add `using Data.Queue`, and both `Queue` and `Queue.from` work bare:

```kex
using Data.Queue

let line -> Queue<String> = Queue.from(["Ada", "Grace"])

main do
  IO.printLine("waiting: ${line}")
end
```

For a use or two, write the type in full instead:
`let line -> Data.Queue.Queue<String> = ...`. A name that several modules
declare, such as `Address`, is [KEXET-0156](../KEXET-0156/) instead, since
no one module can be suggested.
