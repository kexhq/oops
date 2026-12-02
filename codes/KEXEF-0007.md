---
title: KEXEF-0007
---

`busy?` is declared with `let`, but it prints, so calling it in the guard
would print while `status` is matching. It comes with a second error, inside
`busy?`, where the print is.

```kex
let busy?(load: Integer) -> Bool do
  IO.printLine("load is ${load}")
  load > 80
end

foul status(load: Integer) -> String do
  match load do
    l when busy?(l) => "busy"
    _ => "fine"
  end
end

main do
  IO.printLine(status(90))
end
```

```
example.kex:2:15: [KEXEF-0001]: Error, cannot call foul function 'IO.printLine' from pure context
  |
2 |   IO.printLine("load is ${load}")
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
example.kex:8:12: [KEXEF-0007]: Error, cannot call function 'busy?' in a guard: it transitively calls foul operations
  |
8 |     l when busy?(l) => "busy"
  |            ^^^^^^^^
```

Marking `busy?` as `foul` clears the first error and turns the second into
[KEXEF-0005](../KEXEF-0005/).

## Fixing it

Keep `busy?` a pure check and print in `status`, before the `match`:

```kex
let busy?(load: Integer) -> Bool = load > 80

foul status(load: Integer) -> String do
  IO.printLine("load is ${load}")
  match load do
    l when busy?(l) => "busy"
    _ => "fine"
  end
end

main do
  IO.printLine(status(90))
end
```
