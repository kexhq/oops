---
title: KEXET-0476
---

Both `reverse` functions here sit in a `private do ... end` block, one in
`Digits` and one in `Clock`. They are helpers for `mirror?` and `remaining`,
and no code outside their own module can call them. The standard library's
`reverse` does not take an `Integer` either.

```kex
module Digits do
  let mirror?(n: Integer) -> Bool = reverse(n) == "${n}"

  private do
    let reverse(n: Integer) -> String = "${n}".reverse
  end
end

module Clock do
  let remaining(minutes: Integer) -> Integer = reverse(minutes)

  private do
    let reverse(minutes: Integer) -> Integer = 60 - minutes
  end
end

main do
  IO.printLine(reverse(121))
end
```

```
example.kex:18:16: [KEXET-0476]: Error, undefined function: `reverse`. Private to their modules: `Clock.reverse`, `Digits.reverse`
   |
18 |   IO.printLine(reverse(121))
   |                ^^^^^^^^^^^^
```

## Fixing it

Call the public function that does what you need:

```kex
module Digits do
  let mirror?(n: Integer) -> Bool = reverse(n) == "${n}"

  private do
    let reverse(n: Integer) -> String = "${n}".reverse
  end
end

module Clock do
  let remaining(minutes: Integer) -> Integer = reverse(minutes)

  private do
    let reverse(minutes: Integer) -> Integer = 60 - minutes
  end
end

main do
  IO.printLine(Digits.mirror?(121))
end
```

If one of them should be callable from outside, move it out of its
`private do ... end` block.
