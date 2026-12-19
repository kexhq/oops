---
title: KEXET-0580
---

`Answer` declares a constructor called `None`. That name belongs to the
prelude's `Optional`, which `T?` values are built from and matched on, so no
other type may declare it. The same goes for `Just`, `Ok` and `Error`.

```kex
type Answer = Yes | No | None

let reply(answer: Answer) -> String = match answer do
  Yes => "yes"
  No => "no"
  None => "no answer"
end

main do
  IO.printLine(reply(Yes))
end
```

```
example.kex:1:26: [KEXET-0580]: Error, `None` is a constructor of the prelude's `Optional`, which `T?`, `or!` and `.try` build and match, so `Answer` cannot declare one: rename it
  |
1 | type Answer = Yes | No | None
  |                          ^^^^
```

## Fixing it

Give the constructor a name of its own:

```kex
type Answer = Yes | No | Unanswered

let reply(answer: Answer) -> String = match answer do
  Yes => "yes"
  No => "no"
  Unanswered => "no answer"
end

main do
  IO.printLine(reply(Yes))
end
```

If "no answer" means the same as "no value", leave it out of `Answer` and
take an `Answer?` instead:

```kex
type Answer = Yes | No

let reply(answer: Answer?) -> String = match answer do
  Just(Yes) => "yes"
  Just(No) => "no"
  None => "no answer"
end

main do
  IO.printLine(reply(None))
end
```
