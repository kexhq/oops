---
title: KEXET-0509
---

`shout` takes an `Any`, which can be any value at all. Most values have no
`upperCase`, so calling it on `value` is refused even though this program
only passes a `String`.

```kex
let shout(value: Any) -> String = value.upperCase

main do
  IO.printLine(shout("hi"))
end
```

```
example.kex:1:50: [KEXET-0509]: Error, `upperCase` doesn't work on every value an `Any` can hold: check the type first with a `match` (`n: Integer => ...`), or convert it with `.to(T)`
  |
1 | let shout(value: Any) -> String = value.upperCase
  |                                   ^^^^^^^^^^^^^^^
```

Operators are the same. `value * 2` on an `Any` gives this error for `*`.
An `Any` can still be shown with `"${value}"` and compared with `==`.

## Fixing it

Match on the type, and decide what happens to everything else:

```kex
let shout(value: Any) -> String = match value do
  text: String => text.upperCase
  _ => "${value}"
end

main do
  IO.printLine(shout("hi"))
  IO.printLine(shout(42))
end
```

If `shout` is only ever meant for text, write `value: String` instead of
`Any`. A parameter with no type at all is checked at each call, which is
[KEXET-0503](../KEXET-0503/) when a call passes the wrong thing.
