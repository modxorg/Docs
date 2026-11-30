---
title: "xPDO.getTableClass"
description: "Get the class that defines the table for a class."
_old_id: "1832"
_old_uri: "2.x/class-reference/xpdo/xpdo.gettableclass"
---

## xPDO::getTableClass

Returns the name of the class that defines the database table for the given class: the class itself or an ancestor whose map has a `table` entry. Returns `null` if no such class is found. The table name itself comes from [xPDO.getTableName](extending-modx/xpdo/class-reference/xpdo/xpdo.gettablename "xPDO.getTableName").

## Syntax

``` php
string|null getTableClass (string $className)
```

## Example

``` php
$tableClass = $xpdo->getTableClass('modResource');
// 'MODX\Revolution\modResource'
```

## See Also

- [xPDO.getTableName](extending-modx/xpdo/class-reference/xpdo/xpdo.gettablename "xPDO.getTableName")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
