---
title: KEXEP-0094
---

The name between the bars counts the rounds of the loop, from 0. It does not
say how many rounds there are, so a number does not fit.

```kex
main do
  loop do |3|
    IO.printLine("again")
  end
end
```

```
example.kex:2:12: [KEXEP-0094]: Error, expected loop counter name, got Integer [3]
  |
2 |   loop do |3|
  |            ^
```

## Fixing it

To run something three times, use `times`:

```kex
main do
  3.times { |n| IO.printLine("again ${n}") }
end
```

Or name the counter, and leave the loop with `break`:

```kex
main do
  loop do |n|
    break if n == 3
    IO.printLine("again ${n}")
  end
end
```
