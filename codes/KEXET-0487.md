---
title: KEXET-0487
---

`clear` is an `async slot`: the message is sent and `list.clear` returns at
once. Nothing waits for an answer, so there is no wait for `within:` to
limit.

```kex
record ShoppingList do
  items : [String] = []
end

serving ShoppingList do
  async slot clear do
    new.items = []
  end
end

foul reset(list: Server<ShoppingList>) = list.clear(within: 1000)
```

```
example.kex:11:61: [KEXET-0487]: Error, `within:` is not valid on an `async slot`: its sender does not wait
   |
11 | foul reset(list: Server<ShoppingList>) = list.clear(within: 1000)
   |                                                             ^^^^
```

## Fixing it

Drop `within:`:

```kex
record ShoppingList do
  items : [String] = []
end

serving ShoppingList do
  async slot clear do
    new.items = []
  end
end

foul reset(list: Server<ShoppingList>) = list.clear
```

If the caller needs to know the list was cleared, make `clear` a `slot`
instead, declared `-> Void`. Its sender waits, so a call to it can take
`within:`.
