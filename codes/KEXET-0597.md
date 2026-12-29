---
title: KEXET-0597
---

`require:` builds one trait on another. `Named` is built on `Labelled`, and
`Labelled` is built on `Named`, so neither can come first. Both are reported.

```kex
trait Named, require: Labelled do
  name :> String
end

trait Labelled, require: Named do
  label :> String
end
```

```
example.kex:1:1: [KEXET-0597]: Error, `Named` requires itself through `Labelled`: a trait cannot build on itself
  |
1 | trait Named, require: Labelled do
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Keep the `require:` that you need, and remove the other:

```kex
trait Named do
  name :> String
end

trait Labelled, require: Named do
  label :> String
end
```

A type that implements `Labelled` then has to define both `name` and `label`.
