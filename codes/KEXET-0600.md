---
title: KEXET-0600
---

`sort` compares the items of a list with each other. This list holds numbers
and strings, and there is no rule for whether `3` comes before `"two"`.

```kex
main do
  let items = [3, "two", 1]
  IO.printLine(items.sort)
end
```

```
example.kex:3:26: [KEXET-0600]: Error, `sort` cannot order [Integer | String]: `compare` defines no order between Integer and String
  |
3 |   IO.printLine(items.sort)
  |                ^^^^^^^^^^
```

`min` and `max` compare the items too, and give the same error.

## Fixing it

Keep one type in the list:

```kex
main do
  let items = [3, 2, 1]
  IO.printLine(items.sort)
end
```

Or say how to compare them, with `sortBy`. This one sorts by the text of each
item:

```kex
main do
  let items = [3, "two", 1]
  IO.printLine(items.sortBy { |item| "${item}" })
end
```
