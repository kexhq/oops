---
title: KEXEF-0010
---

`holds?` runs the block it is given. `noisy` is a block that prints, so
`holds?(noisy)` in the guard would print while `label` is matching. A guard
has to be pure.

```kex
let holds?(check: Block<Bool>) -> Bool = check()

foul label(n: Integer) -> String do
  let noisy = { IO.printLine("checking"); n > 10 }
  match n do
    _ when holds?(noisy) => "big"
    _ => "small"
  end
end

main do
  IO.printLine(label(12))
end
```

```
example.kex:6:19: [KEXEF-0010]: Error, `holds?` runs what it is handed here, and this carries a foul effect: it cannot be called in a guard
  |
6 |     _ when holds?(noisy) => "big"
  |                   ^^^^^
```

It is the same when `noisy` is a record that holds such a block and
`holds?` runs it.

## Fixing it

Run `holds?` before the `match` and keep only its answer for the guard:

```kex
let holds?(check: Block<Bool>) -> Bool = check()

foul label(n: Integer) -> String do
  let noisy = { IO.printLine("checking"); n > 10 }
  let big = holds?(noisy)
  match n do
    _ when big => "big"
    _ => "small"
  end
end

main do
  IO.printLine(label(12))
end
```
