---
title: "xPDO.getCount"
description: "Retrieves a count of xPDOObjects by the specified array or xPDOCriteria."
_old_id: "1240"
_old_uri: "2.x/class-reference/xpdo/xpdo.getcount"
---

## xPDO::getCount

Retrieves a count of `xPDOObjects` by the specified array or `xPDOCriteria`.

If you specify `select()`, run the query directly. `getCount()` replaces `select()` automatically.

By default, `getCount()` uses `COUNT(DISTINCT primaryKeyField)` based on the primary key definition of the class you specify. When the query has `GROUP BY` or `HAVING`, it wraps the query as `SELECT COUNT(*) FROM (SELECT 1 AS _c ...) cq` so the grouped rows are counted.

### Syntax

``` php
integer getCount (string $className, [mixed $criteria = null])
```

## Example

Get a count of all the Box objects with width 20.

``` php
$total = $xpdo->getCount('Box',array(
   'width' => 20,
));
```

If you pass a query object as the second parameter, its **limit** criteria may be ignored.

``` php
$query = $modx->newQuery('States');
$query->limit(10, 0);  // <-- probably you want to put this line AFTER the getCount

$total_states = $modx->getCount('States',$query);

// If you have 50 states, this may print 50, not 10!  Be careful!
$modx->log(modX::LOG_LEVEL_ERROR, "Total States: $total_states");
```

## See Also

- [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
- [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
- [xPDO](extending-modx/xpdo "xPDO")
