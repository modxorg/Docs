---
title: "xPDO.parseDSN"
description: "Parse a DSN string into its component parts."
_old_id: "1825"
_old_uri: "2.x/class-reference/xpdo/xpdo.parsedsn"
---

## xPDO::parseDSN

Returns an associative array with `dbtype`, `host`, `dbname` and `charset` keys. Pass it to methods such as `xPDOManager::createSourceContainer()`: they take the parsed array, not the raw DSN string.

## Syntax

``` php
array parseDSN (string $string)
```

## Example

``` php
$dsn = 'mysql:host=localhost;dbname=mydb;charset=utf8';
$parts = xPDO::parseDSN($dsn);
// array('dbtype' => 'mysql', 'host' => 'localhost',
//       'dbname' => 'mydb', 'charset' => 'utf8')
```

## See Also

- [xPDOManager.createSourceContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createsourcecontainer "xPDOManager.createSourceContainer")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")