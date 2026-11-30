---
title: "xPDO.getCriteria"
description: "Build an xPDOQuery object for a class."
_old_id: "1818"
_old_uri: "2.x/class-reference/xpdo/xpdo.getcriteria"
---

## xPDO::getCriteria

Builds an `xPDO\Om\xPDOQuery` by calling `newQuery($className, $type, $cacheFlag)`. Any non-object criteria passed as `$type` is treated as a condition and handed to `where()`; there is no lookup of predefined `'object'` or `'collection'` definitions.

## Syntax

``` php
xPDO\Om\xPDOQuery getCriteria (string $className, [string $type = null], [boolean|integer $cacheFlag = true])
```

## Example

``` php
$criteria = $xpdo->getCriteria('modResource', array('published' => 1));
```

## See Also

- [xPDO.getCriteriaType](extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteriatype "xPDO.getCriteriaType")
- [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")