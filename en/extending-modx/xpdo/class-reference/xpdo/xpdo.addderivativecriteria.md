---
title: "xPDO.addDerivativeCriteria"
description: "Add criteria that filters derivative classes by class key."
_old_id: "1820"
_old_uri: "2.x/class-reference/xpdo/xpdo.addderivativecriteria"
---

## xPDO::addDerivativeCriteria

Adds a `class_key` condition to criteria for classes that use single-table inheritance.

When a parent class is marked `inherit="single"`, its derivative classes are stored in the same table and distinguished by `class_key`. This method ensures queries against the parent only return rows of the requested class.

## Syntax

``` php
xPDO\Om\xPDOQuery addDerivativeCriteria (string $className, xPDO\Om\xPDOQuery $criteria)
```

If `$criteria` is not an `xPDOQuery`, it is returned unchanged and no filters are added.

## Example

``` php
$criteria = $xpdo->newQuery('modResource', array('parent' => 12));
$criteria = $xpdo->addDerivativeCriteria('modResource', $criteria);
$resources = $xpdo->getCollection('modResource', $criteria);
```

## See Also

- [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")