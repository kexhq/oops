---
title: KEXET-0565
---

A range pattern such as `1..5` matches a number or a `Char` between its
bounds, or a `Range`. `answer` is a `String`, even when the text in it is a
number, so this line could never match.

```kex
let rate(answer: String) -> String do
  match answer do
    1..5 => "a rating"
    _    => "something else"
  end
end

main do
  IO.printLine(rate("4"))
end
```

```
example.kex:3:5: [KEXET-0565]: Error, a range pattern matches a `Range`, or a number or Char within its bounds, and never a value of type `String`
  |
3 |     1..5 => "a rating"
  |     ^^^^
```

## Fixing it

Turn the text into a number first, and match on that. Text that is not a
number counts as `0` here:

```kex
let rate(answer: String) -> String do
  match Integer.parse(answer).or(0) do
    1..5 => "a rating"
    _    => "something else"
  end
end

main do
  IO.printLine(rate("4"))
end
```
