---
title: KEXET-0531
---

`supports?` is answered from the function's name, which has to be written in
the call as an atom. `"square"` is a `String`.

```kex
module Geometry do
  let square(n: Integer) -> Integer = n * n
end

main do
  IO.printLine(Geometry.module.supports?("square"))
end
```

```
example.kex:6:41: [KEXET-0531]: Error, `supports?` needs a literal atom naming a function of Geometry, as in `supports?(:connect)`
  |
6 |   IO.printLine(Geometry.module.supports?("square"))
  |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

An atom held in a variable is refused too: the name has to be there in the
call.

## Fixing it

Write the name with a colon in front, without quotes:

```kex
module Geometry do
  let square(n: Integer) -> Integer = n * n
end

main do
  IO.printLine(Geometry.module.supports?(:square))
end
```

An atom that names no function of the module is
[KEXET-0532](../KEXET-0532/).
