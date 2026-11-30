---
title: "xPDOQuery.distinct"
description: "Set or clear the DISTINCT flag on the query."
_old_id: "1877"
_old_uri: "2.x/class-reference/xpdoquery/xpdoquery.distinct"
---

## xPDOQuery::distinct

Sets or clears the `DISTINCT` flag:

- `true` or any truthy value — select distinct rows;
- `false` or any falsy value except `null` — clear the flag;
- `null` or no argument — toggle the current flag.

## Syntax

``` php
xPDOQuery distinct ([mixed $on = null])
```

## Example

``` php
$query = $xpdo->newQuery('Box');
$query->distinct(true);
```

## See Also

- [xPDOQuery.select](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.select "xPDOQuery.select")
- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")