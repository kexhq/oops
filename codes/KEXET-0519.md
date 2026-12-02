---
title: KEXET-0519
---

`reduce` starts from `0`, an `Integer`, and passes each step's result to
the next step as `best`. So the block has to give back an `Integer` too.
This one gives back `word`, a `String`.

```kex
let longest(words: [String]) -> Integer = words.reduce(0) { |best, word| word }

main do
  IO.printLine(longest(["kex", "erlang"]))
end
```

```
example.kex:1:55: [KEXET-0519]: Error, the block given to `reduce` must return Integer, but it returns String
  |
1 | let longest(words: [String]) -> Integer = words.reduce(0) { |best, word| word }
  |                                           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Return the same kind of value the block was given as `best`:

```kex
let longest(words: [String]) -> Integer = words.reduce(0) { |best, word| word.count > best then word.count else best }

main do
  IO.printLine(longest(["kex", "erlang"]))
end
```

To get the longest word rather than its length, start from a `String`,
`words.reduce("") { ... }`, and the block must then return a `String`.
