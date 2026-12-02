---
title: KEXET-0510
---

The standard library already gives `String` a `get` that takes an
`Integer`. This `make String` adds a second `get` that takes a `Float`.
`String` and `Float` both come from the standard library, so nothing in
the program owns this overload. Another library could add its own
`get(Float)` on `String` with a different answer, and the two would
clash.

```kex
make String do
  let get(index: Float) -> Char? = this.get(index.round)
end

main do
  IO.printLine("abc".get(1.4))
end
```

```
example.kex:2:3: [KEXET-0510]: Error, `get` for `String` adds to another module's `get`, but none of its types are declared here: define it in a module that declares one of them
  |
2 |   let get(index: Float) -> Char? = this.get(index.round)
  |   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
```

A `get` the standard library cannot tell apart from its own, one that
takes an `Integer`, is [KEXET-0128](../KEXET-0128/) instead.

## Fixing it

Give the function a name of its own:

```kex
make String do
  let nearest(index: Float) -> Char? = this.get(index.round)
end

main do
  IO.printLine("abc".nearest(1.4))
end
```

Or keep the name and take a type the program declares, so the overload
belongs to it:

```kex
record Cursor do
  at : Float
end

make String do
  let get(cursor: Cursor) -> Char? = this.get(cursor.at.round)
end

main do
  IO.printLine("abc".get(Cursor { at: 1.4 }))
end
```
