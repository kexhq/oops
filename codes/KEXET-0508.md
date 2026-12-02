---
title: KEXET-0508
---

`Greeter` requires `greet` to take one `String`. The `Robot` version takes
two, so a caller that only knows it has a `Greeter` would pass one
argument and `Robot`'s `greet` could not run with it.

```kex
trait Greeter do
  greet : String -> String
end

record Robot do
  name : String
end

make Robot, implement: Greeter do
  let greet(first: String, last: String) -> String = "Hello, ${first} ${last}, I am ${@name}"
end

main do
  IO.printLine(Robot { name: "R2" }.greet("Ada", "Lovelace"))
end
```

```
example.kex:9:1: [KEXET-0508]: Error, make Robot, implement: Greeter. `greet` is required to take 1 argument(s), but takes 2
  |
9 | make Robot, implement: Greeter do
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

The receiver is not counted. `Robot` itself is `this`, so the one argument
is the `String` after it.

## Fixing it

Take the arguments the trait lists:

```kex
trait Greeter do
  greet : String -> String
end

record Robot do
  name : String
end

make Robot, implement: Greeter do
  let greet(person: String) -> String = "Hello, ${person}, I am ${@name}"
end

main do
  IO.printLine(Robot { name: "R2" }.greet("Ada Lovelace"))
end
```

When `Robot` needs the longer form as well, give it a second function
with another name next to `greet`.
