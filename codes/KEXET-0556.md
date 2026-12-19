---
title: KEXET-0556
---

`Tally` has a `name` field with no default. `Supervisor.register(Tally)`
names only the type, not a value, so it has nothing to fill `name` with,
neither the first time nor after a restart.

```kex
record Tally do
  name  : String
  count : Integer = 0
end

serving Tally do
  slot add(n: Integer) -> Integer do
    new.count = @count + n
    new.count
  end
end

main do
  let started = Supervisor.start(restart: :only_crashed) do
    Supervisor.register(Tally)
  end
  IO.printLine(started.ok?)
  IO.printLine(Server.of(Tally).add(2))
end
```

```
example.kex:15:25: [KEXET-0556]: Error, `Supervisor.register` starts `Tally` from its field defaults, and `name` has none: give it a default, and do the rest of the setting up in `starting`
   |
15 |     Supervisor.register(Tally)
   |                         ^^^^^
```

## Fixing it

Give every field a default:

```kex
record Tally do
  name  : String  = "tally"
  count : Integer = 0
end

serving Tally do
  slot add(n: Integer) -> Integer do
    new.count = @count + n
    new.count
  end
end

main do
  let started = Supervisor.start(restart: :only_crashed) do
    Supervisor.register(Tally)
  end
  IO.printLine(started.ok?)
  IO.printLine(Server.of(Tally).add(2))
end
```

If a field's starting value must be worked out, give it a placeholder
default and set it in the server's `starting` hook, which runs again after
each restart. A server you start once, with values of your own, can use
`Process.spawn(Tally { name: "visits" })` instead.
