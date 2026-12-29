---
title: KEXET-0583
---

A `rescue` runs when something in the body fails, and that can happen before
`label` gets its value. So a `rescue` can read the function's parameters, but
not the names its body binds.

```kex
let describe(text: String) -> String do
  let label = "number"
  let n = Integer.parse(text).try
  return "${label} ${n}"
rescue return "not a ${label}"
end

main do
  IO.printLine(describe("x"))
end
```

```
example.kex:5:24: [KEXET-0583]: Error, the `rescue` cannot read `label`, which its body binds: the failure can come before `label` is bound. Rescue the step that fails with `trying` after the binding, or take `label` as a parameter
  |
5 | rescue return "not a ${label}"
  |                        ^^^^^
```

## Fixing it

Put `trying` around the step that can fail, after `label` is bound. Its
`rescue` can read `label`:

```kex
let describe(text: String) -> String do
  let label = "number"
  trying do
    let n = Integer.parse(text).try
    "${label} ${n}"
  rescue
    _ => "not a ${label}"
  end
end

main do
  IO.printLine(describe("x"))
end
```
