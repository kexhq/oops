---
title: KEXEP-0131
---

`only:` lists the names to bring in. An operator in that list goes in
parentheses.

```kex
using Rational, only: [+]
```

```
example.kex:1:24: [KEXEP-0131]: Error, an operator in a using option list is written in parentheses: `(+)`
  |
1 | using Rational, only: [+]
  |                        ^
```

## Fixing it

```kex
using Rational, only: [(+)]
```
