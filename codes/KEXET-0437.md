---
title: KEXET-0437
---

`within:` sets how long a call to a server waits for its answer. `2.5` reads
like two and a half seconds, but it is a bare `Float`: `within:` takes a
`Duration`, a whole number of milliseconds, or `:infinity`.

```kex
record ShoppingList do
  items : [String] = []
end

serving ShoppingList do
  slot items -> [String] = @items
end

foul show(list: Server<ShoppingList>) do
  IO.printLine(list.items(within: 2.5).to(String))
end
```

```
example.kex:10:35: [KEXET-0437]: Error, `within:` expects a Duration, Integer milliseconds or :infinity, got Float
   |
10 |   IO.printLine(list.items(within: 2.5).to(String))
   |                                   ^^^
```

## Fixing it

Say what the number is. `2.5.second` is a `Duration`:

```kex
record ShoppingList do
  items : [String] = []
end

serving ShoppingList do
  slot items -> [String] = @items
end

foul show(list: Server<ShoppingList>) do
  IO.printLine(list.items(within: 2.5.second).to(String))
end
```

`within: 2500` waits as long, in milliseconds. If every call on `list` should
wait that long, `list.within(2.5.second)` gives a handle that does, and its
calls need no `within:` of their own.
