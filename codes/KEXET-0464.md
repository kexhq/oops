---
title: KEXET-0464
---

`scores` is a list of numbers, `[Integer]`, but `split` gives back the
words it found, `[String]`. Both sides of `+` must have the same type, so
two lists join only when their elements do. Numbers are the exception: an
`Integer` and a `Float` add up to a `Float`.

```kex
main do
  let scores = [3, 5, 8]
  let typed = "9 12".split(" ")
  IO.printLine(scores + typed)
end
```

```
example.kex:4:25: [KEXET-0464]: Error, operator '+' requires matching types, got [Integer] and [String]
  |
4 |   IO.printLine(scores + typed)
  |                ^^^^^^^^^^^^^^
```

Adding a `String` to something that is not text is
[KEXET-0463](../KEXET-0463/), and adding an optional such as
`scores.first` is [KEXET-0415](../KEXET-0415/).

## Fixing it

Turn the words into numbers first. `Integer.parse` reads each one, and
`.or` says what a word that is not a number counts as:

```kex
main do
  let scores = [3, 5, 8]
  let typed = "9 12".split(" ").map { |word| Integer.parse(word).or(0) }
  IO.printLine(scores + typed)
end
```
