---
title: KEXET-0524
---

A `!` call stores its answer back in the variable: `names.count!` means
`names = names.count`. `names` is a list of strings and `count` answers an
`Integer`, so the answer does not fit.

```kex
main do
  var names = ["Ada", "Bob"]
  names.count!
  IO.printLine(names)
end
```

```
example.kex:3:15: [KEXET-0524]: Error, `count!` rebinds `names` to what `count` returns, Integer, but `names` is [String]: bind the result with `let` instead, or call a function that returns [String]
  |
3 |   names.count!
  |   ^^^^^^^^^^^^
```

## Fixing it

Leave out the `!`, and give the answer a name of its own:

```kex
main do
  let names = ["Ada", "Bob"]
  let total = names.count
  IO.printLine(total)
end
```

Use `!` with functions that answer the type they were called on, such as
`names.push!("Eve")` or `names.sort!`.
