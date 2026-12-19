---
title: KEXET-0536
---

`Executable` is one of the constructors of `FS.Permission`. That type's
constructors are always written after its full name, so a bare
`Executable` is refused here, and it would be refused under `using FS` as
well.

```kex
main do
  match FS.File.changePermission("deploy.sh", [Executable]) do
    Ok(_) => IO.printLine("deploy.sh can run now")
    Error(_) => IO.printLine("could not change deploy.sh")
  end
end
```

```
example.kex:2:48: [KEXET-0536]: Error, `Executable` is a constructor of FS.Permission, which is always written with its type name: `FS.Permission.Executable`, never bare
  |
2 |   match FS.File.changePermission("deploy.sh", [Executable]) do
  |                                                ^^^^^^^^^^
```

## Fixing it

Write the constructor with its type:

```kex
main do
  match FS.File.changePermission("deploy.sh", [FS.Permission.Executable]) do
    Ok(_) => IO.printLine("deploy.sh can run now")
    Error(_) => IO.printLine("could not change deploy.sh")
  end
end
```

The other two, `Readable` and `Writable`, are written the same way. Bare,
they name the prelude's traits instead, which is
[KEXET-0517](../KEXET-0517/).
