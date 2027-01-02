---
title: "xPDO.getConnection"
description: "Get a connection from the connection pool."
_old_id: "1827"
_old_uri: "2.x/class-reference/xpdo/xpdo.getconnection"
---

## xPDO::getConnection

Returns the current database connection, selecting one from the pool when `xPDO::OPT_CONNECTIONS` is configured. Returns an `xPDOConnection` instance or `null` if none is available. The underlying `PDO` object is at the connection's `->pdo` property.

## Syntax

``` php
xPDOConnection|null getConnection ([array $options = array()])
```

## Example

``` php
$connection = $xpdo->getConnection();
if ($connection) {
    $pdo = $connection->pdo;
}
```

## See Also

- [xPDO.addConnection](extending-modx/xpdo/class-reference/xpdo/xpdo.addconnection "xPDO.addConnection")
- [xPDO.connect](extending-modx/xpdo/class-reference/xpdo/xpdo.connect "xPDO.connect")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")