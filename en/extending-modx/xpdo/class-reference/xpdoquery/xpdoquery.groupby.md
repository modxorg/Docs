---
title: "xPDOQuery.groupby"
description: "Add a GROUP BY clause to the query."
_old_id: "1291"
_old_uri: "2.x/class-reference/xpdoquery/xpdoquery.groupby"
---

## xPDOQuery::groupby

Adds `GROUP BY`. `$column` accepts:

- a field name;
- an `xPDOExpression`, whose raw SQL is inserted verbatim — for example, `$query->groupby($xpdo->expression('YEAR(createdon)'))`.

## Syntax

``` php
xPDOQuery groupby (string|xPDOExpression $column, [string $direction = ''])
```

## Example

Get the `type` values among Boxes that have a Box at least 15 wide.

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'width' => 15,
));
$query->groupby('type');
$boxes = $xpdo->getCollection('Box',$query);
```

## See Also

- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
