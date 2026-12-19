---
title: KEXET-0447
---

`after timeout:` waits for a `Duration`, such as `5.second`, or a whole
number of milliseconds. `waits.get("job")` is an `Integer?`, because the
map may have no entry for `"job"`, and `receive` cannot wait for a time
that might not be there.

```kex
foul waitForJob(waits: Map<String, Integer>) do
  receive do
    job: String => IO.printLine("got ${job}")
  after timeout: waits.get("job")
    IO.printLine("no job in time")
  end
end
```

```
example.kex:4:27: [KEXET-0447]: Error, `after timeout:` takes a Duration or Integer milliseconds, but got Integer?
  |
4 |   after timeout: waits.get("job")
  |                  ^^^^^^^^^^^^^^^^
```

## Fixing it

Say how long to wait when the map has no entry. `.or` gives a plain
`Integer`:

```kex
foul waitForJob(waits: Map<String, Integer>) do
  receive do
    job: String => IO.printLine("got ${job}")
  after timeout: waits.get("job").or(5000)
    IO.printLine("no job in time")
  end
end
```

A span with its unit is accepted as it is: `after timeout: 5.second`.
