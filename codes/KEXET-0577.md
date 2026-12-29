---
title: KEXET-0577
---

An alias is another name for a type. `UserId` is another name for
`AccountId`, which is another name for `UserId`, so neither says what an id
is. Both lines are reported.

```kex
type UserId = AccountId
type AccountId = UserId

main do
  let id: UserId = 7
  IO.printLine(id)
end
```

```
example.kex:1:1: [KEXET-0577]: Error, the type alias `UserId` never reaches a type: expanding it comes back to `AccountId`. Give the cycle a constructor (`type AccountId = | ...`) or make one alias name a type that is not an alias
  |
1 | type UserId = AccountId
  | ^^^^^^^^^^^^^^^^^^^^^^^
example.kex:2:1: [KEXET-0577]: Error, the type alias `AccountId` never reaches a type: expanding it comes back to `AccountId`. Give the cycle a constructor (`type AccountId = | ...`) or make one alias name a type that is not an alias
  |
2 | type AccountId = UserId
  | ^^^^^^^^^^^^^^^^^^^^^^^
```

## Fixing it

Make one of them name a real type:

```kex
type UserId = AccountId
type AccountId = Integer

main do
  let id: UserId = 7
  IO.printLine(id)
end
```

A type that holds itself needs a constructor in between, as in
`type Tree = Leaf | Node(Tree, Tree)`.
