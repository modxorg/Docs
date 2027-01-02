---
title: "xPDOQuery.where"
description: "Add a WHERE condition to the query."
_old_id: "1300"
_old_uri: "2.x/class-reference/xpdoquery/xpdoquery.where"
---

## xPDOQuery::where

Adds a `WHERE` condition. Put the operator after a colon in the key:

``` php
array('attribute:operator' => 'value')
```

| Operator                 | Symbol   | Example                                                       |
| ------------------------ | -------- | ------------------------------------------------------------- |
| Equals                   | _none_   | `$query->where(array('width' => 15));`                        |
| Not Equals               | !=       | `$query->where(array('width:!=' => 15));`                     |
| Greater Than             | >        | `$query->where(array('width:>' => 15));`                      |
| Less Than                | <        | `$query->where(array('width:<' => 15));`                      |
| Greater Than or Equal to | >=       | `$query->where(array('width:>=' => 15));`                     |
| Less Than or Equal to    | <=       | `$query->where(array('width:<=' => 15));`                     |
| Like                     | LIKE     | `$query->where(array('width:LIKE' => '%15%'));`               |
| Not Like                 | NOT LIKE | `$query->where(array('width:NOT LIKE' => '%15%'));`           |
| Exists in                | IN       | `$query->where(array('width:IN' => array(15,16,17,20)));`     |
| Not Exists in            | NOT IN   | `$query->where(array('width:NOT IN' => array(15,16,17,20)));` |
| Is Null                  | IS       | `$query->where(array('width:IS' => null));`                   |

The table shows common operators, not the full list. xPDO 3.2.0 also supports `<=>`, `BETWEEN`, `NOT BETWEEN`, `IS NULL`, `IS NOT NULL`, `EXISTS`, `NOT EXISTS`, `MATCH`, `COALESCE`, `GREATEST`, `LEAST`, `MAX`, `MIN` and `AVG`. The fourth argument `$binding` is ignored in xPDO 3.2.0.

## Syntax

``` php
xPDOQuery where ([mixed $conditions = ''],
    [string $conjunction = xPDOQuery::SQL_AND],
    [mixed $binding = null],
    [integer $condGroup = 0])
```

## Examples

All Boxes 15 wide:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'width' => 15,
));
$boxes = $xpdo->getCollection('Box',$query);
```

A value may also be an [xPDOExpression](extending-modx/xpdo/class-reference/xpdoexpression "xPDOExpression"), which is inlined as raw SQL rather than bound as a parameter:

``` php
$query = $xpdo->newQuery('modResource');
$query->where(array(
   'createdon:<=' => $xpdo->expression('NOW()'),
));
```

Boxes 15 or 10 wide:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array('width' => 15));
$query->where(array('width' => 10),xPDOQuery::SQL_OR); // you can use orCondition here as well
$boxes = $xpdo->getCollection('Box',$query);
```

The same through `SQL_OR` in the second call:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   array( // two arrays used to contain the OR statement within the listed conditions
      'width' => 15
   ),
   array(
      'width' => 10
   )
),xPDOQuery::SQL_OR); // use one array if no additional where statements are used.
$boxes = $xpdo->getCollection('Box',$query);
```

The same with nested arrays:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   array(
      'width' => 15
   ),
   array(
      'OR:width:=' => 10
   )
));
$boxes = $xpdo->getCollection('Box',$query);
```

Boxes at least 15 wide, except 23:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'width:>=' => 15,
   'width:!=' => 23,
));
$boxes = $xpdo->getCollection('Box',$query);
```

Boxes with `q` in the name:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'name:LIKE' => '%q%',
));
$boxes = $xpdo->getCollection('Box',$query);
```

Combine `AND` and `OR`: width 15 or 10, height from 10 to 15:

``` php
$query = $xpdo->newQuery('Box');
$query->where(array(
   array(
      'width:=' => 15, // note that adding 'AND:' or 'OR:' in front of the attribute, an operator must be used ':='
      'OR:width:=' => 10
   ),
   array(
      'AND:height:>=' => 10,
      'AND:height:<=' => 15
   )
));
$boxes = $xpdo->getCollection('Box',$query);
```

### More Complex Examples

With joined tables, `where()` keys must use the **class alias** that owns the attribute, not the class name. This query goes to [getCollectionGraph](extending-modx/xpdo/retrieving-objects/graphs "getCollectionGraph"); `myTable` is joined to the user profile.

``` php
$query = $modx->newQuery('myTable');
$query->where(array('Profile.fullname:LIKE' => '%Company%'));
$records = $this->ParentCMS->getCollectionGraph('myTable', '{"modUser": {"Profile":{} } }',$query);
```

You can pass the criteria array as `newQuery()`'s second argument. `Resource` is the alias declared for `modTemplateVarResource` in the schema:

``` php
$criteria = array();
$criteria['modTemplateVarResource.tmplvarid'] = 9;
$criteria['modTemplateVarResource.value:IN'] = array('Red','Green','Blue');
$criteria['Resource.template'] = 2;
$criteria = $modx->newQuery('modTemplateVarResource', $criteria);
$tvrs = $modx->getCollectionGraph('modTemplateVarResource','{"Resource":{}}', $criteria);
```

Subquery examples:

<http://forums.modx.com/index.php?topic=60287.0>
<https://github.com/netProphET/revolution/commit/464b8ff3d05f7114412ef19c3ec4729fa78ffeba>

## See Also

- [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
