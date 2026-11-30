---
title: "xPDOQuery.prepare"
description: "Prepare the query for execution."
_old_id: "1885"
_old_uri: "2.x/class-reference/xpdoquery/xpdoquery.prepare"
---

## xPDOQuery::prepare

Builds the query's SQL string and returns a `PDOStatement`, or `null` if the query could not be prepared. It does not return the query, so you cannot chain it. Call it before `toSQL()` when you need the generated SQL before running the query.

## Syntax

``` php
PDOStatement|null prepare ([array $bindings = array()], [boolean $byValue = true], [boolean|integer $cacheFlag = null])
```

## Example

``` php
$query = $xpdo->newQuery('Box');
$query->where(array('width:>' => 10));
$query->prepare();
echo $query->toSQL();
```

## See Also

- [xPDOCriteria.toSQL](extending-modx/xpdo/class-reference/xpdocriteria/xpdocriteria.tosql "xPDOCriteria.toSQL")
- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")