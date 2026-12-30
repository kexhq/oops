---
title: KEXEP-0006
---

`module Tools` without a `do` says that the whole file is the module, so it has
to come first. Here `double` is above it.

```kex
let double(n: Integer) -> Integer = n * 2

module Tools

let triple(n: Integer) -> Integer = n * 3
```

```
example.kex:3:13: [KEXEP-0006]: Error, standalone 'module' must be the first statement in a file
  |
3 | module Tools
  |             ^
```

## Fixing it

Move the `module` line to the top. Everything below it is in the module:

```kex
module Tools

let double(n: Integer) -> Integer = n * 2

let triple(n: Integer) -> Integer = n * 3
```

To have a module beside other code in one file, give it a body with
`module Tools do ... end`.
