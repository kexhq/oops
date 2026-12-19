---
title: KEXET-0564
---

`parse` fails with either case of `ParseError`. The `rescue` of `portOr`
has an arm for `Empty` only, so a `NotANumber` from the `.try` would have
nowhere to go.

```kex
type ParseError = Empty | NotANumber(String)

let parse(text: String) -> Integer or! ParseError do
  return Error(Empty) if text.empty?
  match Integer.parse(text) do
    Ok(n) => Ok(n)
    Error(_) => Error(NotANumber(text))
  end
end

let portOr(text: String) -> Integer do
  parse(text).try
rescue
  Empty => return 80
end

main do
  IO.printLine(portOr("8080"))
end
```

```
example.kex:12:18: [KEXET-0564]: Error, this `.try` can fail with NotANumber (ParseError), which no arm of the `rescue` takes: add an arm for each, or a catch-all `_ => ...`
   |
12 |   parse(text).try
   |   ^^^^^^^^^^^^^^^
```

## Fixing it

Add an arm for each case the `.try` can fail with:

```kex
type ParseError = Empty | NotANumber(String)

let parse(text: String) -> Integer or! ParseError do
  return Error(Empty) if text.empty?
  match Integer.parse(text) do
    Ok(n) => Ok(n)
    Error(_) => Error(NotANumber(text))
  end
end

let portOr(text: String) -> Integer do
  parse(text).try
rescue
  Empty => return 80
  NotANumber(_) => return 80
end

main do
  IO.printLine(portOr("8080"))
end
```

When every case is handled alike, one catch-all arm, `_ => return 80`,
does it.
