---
title: KEXEP-0079
---

The name between the bars gives the matched value a name to use in the arms.
`5` is not a name.

```kex
main do
  let scores = [3, 5]
  match scores.count do |5|
    0 => IO.printLine("no scores")
    _ => IO.printLine("some scores")
  end
end
```

```
example.kex:3:26: [KEXEP-0079]: Error, expected name in match subject binding, got Integer [5]
  |
3 |   match scores.count do |5|
  |                          ^
```

## Fixing it

Write a name there. Values to compare with go in the arms:

```kex
main do
  let scores = [3, 5]
  match scores.count do |n|
    0 => IO.printLine("no scores")
    _ => IO.printLine("${n} scores")
  end
end
```

Leave out the bars when no arm needs the value.
