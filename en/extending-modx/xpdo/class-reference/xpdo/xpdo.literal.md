---
title: "xPDO.literal"
description: "Trim quote and escape characters from a string."
_old_id: "1844"
_old_uri: "2.x/class-reference/xpdo/xpdo.literal"
---

## xPDO::literal

Trims quote and escape characters from both ends of a string, so the value can go into raw SQL as an already-unquoted identifier or literal. It does **not** escape or quote the value and must not be used to sanitize user input. Use prepared statements with bound parameters wherever possible.

## Syntax

``` php
string literal (string $string)
```

## Example

``` php
$tableName = $xpdo->literal($xpdo->getTableName('Box'));
$sql = 'SELECT * FROM ' . $tableName;
```

## See Also

- [xPDO.escape](extending-modx/xpdo/class-reference/xpdo/xpdo.escape "xPDO.escape")
- [xPDO.quote](extending-modx/xpdo/class-reference/xpdo/xpdo.quote "xPDO.quote")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
