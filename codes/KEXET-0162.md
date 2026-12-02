---
title: KEXET-0162
---

`size = 16` assigns to a variable that `main` never declared. `Small` and
`Large` each have a `size`, but those are values of their modules, and
neither is in reach of `main`.

```kex
module Small do
  let size = 8
end

module Large do
  let size = 32
end

main do
  size = 16
end
```

```
example.kex:10:3: [KEXET-0162]: Error, undefined variable: `size`. Not visible here: `Large.size`, `Small.size`
   |
10 |   size = 16
   |   ^^^^^^^^^
```

## Fixing it

Declare the variable with `var`. It can start from one of the modules'
values:

```kex
module Small do
  let size = 8
end

module Large do
  let size = 32
end

main do
  var size = Small.size
  size = 16
  IO.printLine(size)
end
```
