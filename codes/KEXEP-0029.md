---
title: KEXEP-0029
---

A trait holds two things: signatures of functions a type must have, and `let`
functions that every such type gets. A piece of text on its own is neither.

```kex
trait Describable do
  "Things that have a label"
  label :> String
end
```

```
example.kex:2:3: [KEXEP-0029]: Error, unexpected token in trait body
  |
2 |   "Things that have a label"
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Make it a comment, with `#`:

```kex
trait Describable do
  # Things that have a label
  label :> String
end
```
