---
title: KEXET-0477
---

Two modules declare `reverse`, and each is out of reach for its own reason.
`Digits.reverse` is public, but `main` does not import `Digits`.
`Clock.reverse` is private to `Clock`, and only `remaining` uses it.

```kex
module Digits do
  let reverse(n: Integer) -> String = "${n}".reverse
end

module Clock do
  let remaining(minutes: Integer) -> Integer = reverse(minutes)

  private do
    let reverse(minutes: Integer) -> Integer = 60 - minutes
  end
end

main do
  IO.printLine(reverse(123))
end
```

```
example.kex:14:16: [KEXET-0477]: Error, undefined function: `reverse`. Not imported here: `Digits.reverse`. Private to their modules: `Clock.reverse`
   |
14 |   IO.printLine(reverse(123))
   |                ^^^^^^^^^^^^
```

## Fixing it

Import `Digits`, the module whose `reverse` is public:

```kex
module Digits do
  let reverse(n: Integer) -> String = "${n}".reverse
end

module Clock do
  let remaining(minutes: Integer) -> Integer = reverse(minutes)

  private do
    let reverse(minutes: Integer) -> Integer = 60 - minutes
  end
end

using Digits

main do
  IO.printLine(reverse(123))
end
```
