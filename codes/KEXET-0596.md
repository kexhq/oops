---
title: KEXET-0596
---

`Mapped` describes containers: its `F<_>` stands for a type that holds
another, like a list. `Sized` has no such parameter. A trait can only require
traits that take the same parameters it takes.

```kex
trait Sized do
  size :> Integer
end

trait Mapped<F<_>>, require: Sized do
  mapped : F<A> -> F<A>
end
```

```
example.kex:5:30: [KEXET-0596]: Error, `Mapped` cannot require `Sized`: a required trait takes the same parameters as the trait requiring it, of the same kinds, and `Sized` takes no parameters where `Mapped` takes <F<_>>
  |
5 | trait Mapped<F<_>>, require: Sized do
  |                              ^^^^^
```

## Fixing it

Drop the `require:`, and let a type implement each trait on its own:

```kex
trait Sized do
  size :> Integer
end

trait Mapped<F<_>> do
  mapped : F<A> -> F<A>
end
```
