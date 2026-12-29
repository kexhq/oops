---
title: KEXET-0598
---

Kex compiles to BEAM modules, and the BEAM gives each of them a function
called `module_info`, with no parameters or with one. A program cannot have
its own.

```kex
let module_info(name: String) -> String = "module ${name}"

main do
  IO.printLine(module_info("Menu"))
end
```

```
example.kex:1:1: [KEXET-0598]: Error, `module_info` is a function every BEAM module already has, with no parameter or one, so a program cannot declare it: rename it
  |
1 | let module_info(name: String) -> String = "module ${name}"
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Pick another name:

```kex
let describeModule(name: String) -> String = "module ${name}"

main do
  IO.printLine(describeModule("Menu"))
end
```
