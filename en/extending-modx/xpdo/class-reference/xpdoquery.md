---
title: "xPDOQuery"
_old_id: "1289"
_old_uri: "2.x/class-reference/xpdoquery"
---

`xPDOQuery` extends `xPDOCriteria` and builds SQL queries as objects. The queries work with multiple database types, stay readable and can be built step by step.

1. [xPDOQuery.andCondition](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.andcondition)
2. [xPDOQuery.command](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.command)
3. [xPDOQuery.condition](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.condition)
4. [xPDOQuery.distinct](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.distinct)
5. [xPDOQuery.from](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.from)
6. [xPDOQuery.groupby](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.groupby)
7. [xPDOQuery.having](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.having)
8. [xPDOQuery.innerJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.innerjoin)
9. [xPDOQuery.isConditionalClause](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.isconditionalclause)
10. [xPDOQuery.isValidClause](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.isvalidclause)
11. [xPDOQuery.join](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.join)
12. [xPDOQuery.leftJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.leftjoin)
13. [xPDOQuery.limit](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.limit)
14. [xPDOQuery.orCondition](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.orcondition)
15. [xPDOQuery.prepare](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.prepare)
16. [xPDOQuery.rightJoin](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.rightjoin)
17. [xPDOQuery.select](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.select)
18. [xPDOQuery.set](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.set)
19. [xPDOQuery.setClassAlias](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.setclassalias)
20. [xPDOQuery.sortby](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.sortby)
21. [xPDOQuery.where](extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.where)

## Examples

Get the first four Boxes that:

1. have an Owner whose name contains `a`;
2. are at least 10 wide;
3. are not 2 high;
4. are `red`, `blue` or `green`;
5. are sorted by name ascending, then by height descending.

``` php
$query = $xpdo->newQuery('Box');
// Remember: syntax here is classname, your alias. Note that filters use the alias.
$query->innerJoin('Owner','User');
// the Owner is actually a User object, defined as Owner in the relationship alias
$query->where(array(
    'Owner.name:LIKE' => '%a%',
    'Box.width:>=' => 10,
    'Box.height:!=' => 2,
    'Box.color:IN' => array('red','green','blue'),
));
$query->sortby('Box.name','ASC');
$query->sortby('Box.height','DESC');
$query->limit(4);
$boxes = $xpdo->getCollection('Box',$query);
```

### Nested conditions

``` php
$query = $xpdo->newQuery('Person');
$query->where(array(
    array(
        'first_name:=' => 'Bob',
        array(
            'OR:last_name:LIKE' => 'Boblablaw',
            'AND:gender:=' => 'M',
        ),
    ),
    'password:!=' => null,
));
```


``` php
(
  (      `Person`.`first_name` = 'Bob'
    OR ( `Person`.`last_name` LIKE 'Boblablaw' AND `Person`.`gender` = 'M' )
  )
  AND password IS NOT NULL
)
```

When a condition is in the key, as in `'OR:disabled:!=' => true`, include the operator explicitly: `'AND:gender:=' => 'M'`.

### Valid Operators

``` php
$c = $xpdo->newQuery('Person');
$c->where(array(
  'name:=' => 'John', /* Equal To */
  'name:!=' => 'Sue', /* Unequal To */
  'age:>' => '21', /* Greater Than */
  'age:>=' => '21', /* Greater Than or Equal To */
  'age:<' => '18', /* Less Than */
  'age:<=' => '18', /* Less Than or Equal To */
  'search:LIKE' => 'Term', /* LIKE statement */
  'field' => null, /* check for NULL */
  'ids:IN' => array(1,2,3), /* IN statement */
));
```

`prepare()` returns `PDOStatement|null`, not the query object.

The operator list above is not exhaustive: xPDO 3.2.0 also supports `<=>`, `BETWEEN`, `IS NULL`, `EXISTS`, `MATCH`, `COALESCE`, `GREATEST`, `LEAST`, `MAX`, `MIN` and `AVG`.

## Debugging

Call `prepare()` and print `toSQL()` to see the generated SQL:

``` php
$c = $xpdo->newQuery('Person');
// add filters here...
$c->prepare();
print $c->toSQL();
```

## See Also

- [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
- [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
