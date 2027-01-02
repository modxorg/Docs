---
title: "xPDO.getDriver"
description: "Get the current database driver object."
_old_id: "1838"
_old_uri: "2.x/class-reference/xpdo/xpdo.getdriver"
---

## xPDO::getDriver

Returns the `xPDO\Om\xPDODriver` object used by the xPDO instance. To get the name of the driver (for example `mysql`), read `$xpdo->getOption('dbtype')`.

## Syntax

``` php
xPDO\Om\xPDODriver|null getDriver ()
```

## Example

``` php
$driver = $xpdo->getDriver();
```

## See Also

- [xPDO.getConnection](extending-modx/xpdo/class-reference/xpdo/xpdo.getconnection "xPDO.getConnection")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")