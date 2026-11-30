---
title: "xPDOQuery.isConditionalClause"
description: "Check whether a string is a conditional clause."
_old_id: "1884"
_old_uri: "2.x/class-reference/xpdoquery/xpdoquery.isconditionalclause"
---

## xPDOQuery::isConditionalClause

Checks whether a string is a conditional clause: whether it holds an operator and must be parsed as a condition, not a plain value or column name. A string that fails the SQL-clause check throws `xPDOException`.

## Syntax

``` php
boolean isConditionalClause (string $string)
```

## Example

``` php
if ($query->isConditionalClause('width:>')) {
    // treated as a condition
}
```

## See Also

- [xPDOQuery.where](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.where "xPDOQuery.where")
- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")