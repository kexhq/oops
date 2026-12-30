---
title: KEXEP-0155
---

`trying` runs steps that can fail, and its `rescue` says what to do when one
does. This one has no `rescue`.

```kex
main do
  let port = trying do
    Integer.parse("x").try
  end
  IO.printLine(port)
end
```

```
example.kex:4:3: [KEXEP-0155]: Error, 'trying' block requires 'rescue'
  |
4 |   end
  |   ^^^
```

## Fixing it

Add a `rescue`:

```kex
main do
  let port = trying do
    Integer.parse("x").try
  rescue
    _ => 80
  end
  IO.printLine(port)
end
```

When a default is all you need, `Integer.parse("x").or(80)` is shorter.
