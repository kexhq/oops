---
title: KEXET-0573
---

`~take(2)` fixes `take`'s first argument, the collection, to `2`. `take`
has a form for every kind of collection, and the capture does not say
which one it means.

```kex
main do
  let rows = [[1, 2, 3], [4, 5, 6]]
  IO.printLine(rows.map(~take(2)))
end
```

```
example.kex:3:25: [KEXET-0573]: Error, `~take` with 1 argument(s) leaves open one of several forms:

take : Range<A> -> Integer -> [A]

take : Feed<A> -> Integer -> [A]

take : Binary -> Integer -> Binary

take : String -> Integer -> String

take : [A] -> Integer -> [A]

take : {A: B} -> Integer -> [(A, B)]

write a block that calls the one you mean
  |
3 |   IO.printLine(rows.map(~take(2)))
  |                         ^^^^^^^^
```

## Fixing it

Write a block that calls `take` on each row:

```kex
main do
  let rows = [[1, 2, 3], [4, 5, 6]]
  IO.printLine(rows.map { |row| row.take(2) })
end
```

`&.take(2)` is a shorter way to write the same block.
