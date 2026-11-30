---
title: "xPDO.getCriteriaType"
description: "Get the type of a criteria object."
_old_id: "1819"
_old_uri: "2.x/class-reference/xpdo/xpdo.getcriteriatype"
---

## xPDO::getCriteriaType

Returns the type of the passed criteria value:

- a PHP type name (`integer`, `string`, `array`, and so on) for scalars;
- `xPDOCriteria` or `xPDOQuery` for the corresponding objects;
- `null` when the object is not valid criteria.

## Syntax

``` php
string|null getCriteriaType (mixed $criteria)
```

## Example

``` php
$type = $xpdo->getCriteriaType(42);
// 'integer'

$type = $xpdo->getCriteriaType(array('name' => 'John'));
// 'array'

$criteria = $xpdo->newQuery('modResource');
$type = $xpdo->getCriteriaType($criteria);
// 'xPDOQuery'
```

## See Also

- [xPDO.getCriteria](extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteria "xPDO.getCriteria")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")