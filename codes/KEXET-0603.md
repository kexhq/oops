---
title: KEXET-0603
---

A signature with `:` lists every parameter. In a `make User` block, the first
one is the `User` the function is called on, and this signature starts with a
`String` instead.

```kex
record User do
  name : String
end

make User do
  greet : String -> String
  let greet(word) = "${word}, ${@name}!"
end

main do
  IO.printLine(User { name: "Ada" }.greet("Hello"))
end
```

```
example.kex:6:3: [KEXET-0603]: Error, `:` writes every parameter, and in a `make` block the first is the receiver: declare `greet : This -> ...`, or leave the receiver out with `greet :> ...`
  |
6 |   greet : String -> String
  |   ^^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Use `:>`, which leaves the receiver out:

```kex
record User do
  name : String
end

make User do
  greet :> String -> String
  let greet(word) = "${word}, ${@name}!"
end

main do
  IO.printLine(User { name: "Ada" }.greet("Hello"))
end
```

`greet : This -> String -> String` says the same thing in full.
