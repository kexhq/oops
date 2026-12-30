---
title: KEXEP-0026
---

A single capital letter stands for "some type", as in `[A]`. It cannot also be
the name of one trait.

```kex
trait D do
  label :> String
end
```

```
example.kex:1:9: [KEXEP-0026]: Error, `D` is a type parameter, so it cannot name a trait. Give it a longer name
  |
1 | trait D do
  |         ^^
```

The same rule for a type is [KEXEP-0011](../KEXEP-0011/), and for a record
[KEXEP-0020](../KEXEP-0020/).

## Fixing it

Use a whole word:

```kex
trait Describable do
  label :> String
end
```
