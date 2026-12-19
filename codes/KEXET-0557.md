---
title: KEXET-0557
---

`take` sits in the `private do ... end` block of `serving Ticket`. `main` is
not part of `Ticket`'s own code, so it cannot send `take`, even though it
holds the server's handle.

```kex
record Ticket do
  issued : Integer = 0
end

serving Ticket do
  private do
    slot take -> Integer do
      new.issued = @issued + 1
      new.issued
    end
  end
end

make Server<Ticket> do
  foul takeTwo -> [Integer] = [this.take.or(0), this.take.or(0)]
end

main do
  let tickets = Process.spawn(Ticket {})
  IO.printLine(tickets.take.or(0))
end
```

```
example.kex:20:16: [KEXET-0557]: Error, `take` is a private slot of `serving Ticket`. Only the code of `Ticket` itself can send it: its `serving` block, its `make` blocks, and the module that declares it
   |
20 |   IO.printLine(tickets.take.or(0))
   |                ^^^^^^^
```

## Fixing it

Use what the server offers in public. Here that is `takeTwo`, a function in
`make Server<Ticket>` that may send the private slot:

```kex
record Ticket do
  issued : Integer = 0
end

serving Ticket do
  private do
    slot take -> Integer do
      new.issued = @issued + 1
      new.issued
    end
  end
end

make Server<Ticket> do
  foul takeTwo -> [Integer] = [this.take.or(0), this.take.or(0)]
end

main do
  let tickets = Process.spawn(Ticket {})
  IO.printLine(tickets.takeTwo)
end
```

If code outside `Ticket` should send `take` directly, move it out of the
`private` block.
