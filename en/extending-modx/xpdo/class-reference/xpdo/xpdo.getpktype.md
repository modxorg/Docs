---
title: "xPDO.getPKType"
description: "Get the PHP type of the primary key field(s) for a class."
_old_id: "1811"
_old_uri: "2.x/class-reference/xpdo/xpdo.getpktype"
---

## xPDO::getPKType

Returns the `phptype` of a class's primary key field:

- A compound primary key yields an array of types keyed by the primary key column names.
- A single primary key yields a string.
- No primary key yields `null`.

## Syntax

``` php
mixed getPKType (string $className, [mixed $pk = false])
```

- `$className` — the class to look up.
- `$pk` — an optional specific primary key column (or columns) to get the type(s) for. When omitted, the type is resolved from the class's primary key.

## Example

``` php
$type = $xpdo->getPKType('modResource');
// 'integer'
```

## See Also

- [xPDO.getPK](extending-modx/xpdo/class-reference/xpdo/xpdo.getpk "xPDO.getPK")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")