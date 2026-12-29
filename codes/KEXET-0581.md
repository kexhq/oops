---
title: KEXET-0581
---

`BEAM.` calls an Erlang function directly. Kex converts the result to the type
you declare, but only the result as a whole. Erlang answers a list of numbers
here, and Kex does not go through the list to make each one a `Char`.

```kex
main do
  let letters: [Char] = BEAM.erlang.atom_to_list(:hi)
  IO.printLine(letters)
end
```

```
example.kex:2:49: [KEXET-0581]: Error, this `BEAM.` call is expected to give `[Char]`, but a `Char` inside an Erlang value is not converted: only a whole result is. Give each `Char` a `BEAM.` call of its own whose result is declared `Char`, such as `let first: Char = BEAM.lists.nth(1, items)`
  |
2 |   let letters: [Char] = BEAM.erlang.atom_to_list(:hi)
  |                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Take one value per call, so that the `Char` is the whole result:

```kex
main do
  let first: Char = BEAM.lists.nth(1, BEAM.erlang.atom_to_list(:hi))
  IO.printLine(first)
end
```

Or declare what Erlang really gives, `[Integer]`, and work with the numbers.
Often a Kex function does the job without `BEAM.`: `kex -s` lists them.
