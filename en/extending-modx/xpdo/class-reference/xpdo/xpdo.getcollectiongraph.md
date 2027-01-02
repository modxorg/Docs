---
title: "xPDO.getCollectionGraph"
description: "Retrieves a collection of xPDOObjects and related objects by the specified xPDOCriteria."
_old_id: "1239"
_old_uri: "2.x/class-reference/xpdo/xpdo.getcollectiongraph"
---

## xPDO::getCollectionGraph

Retrieves a collection of `xPDOObjects` and related objects by the specified `xPDOCriteria`.

If none are found, returns an empty array.

## Syntax

``` php
array getCollectionGraph (string $className, array|str $graph, [xPDOCriteria|array|str|int $criteria = null], [bool|int $cacheFlag = true])
```

When xPDO map and class files come from an XML schema, the class name is **not** the same as the table name. Check the schema XML file:

``` php
<object class="MyClassName" table="my_class_name" extends="xPDOObject">
```

## Example

Get a collection of Box objects with related BoxColors and Color objects, where the Box has a width of 40.

``` php
$boxes = $xpdo->getCollectionGraph('Box', '{"BoxColors":{"Color":{}}}', array('Box.width' => 40));
foreach ($boxes as $box) {
    foreach ($box->getMany('BoxColors') as $boxColor) {
        echo "A box with width of 40 and a color of " . $boxColor->getOne('Color')->get('name') . " was found.\n";
    }
}
```

**No additional queries**
The main benefit of using getCollectionGraph is to retrieve data from related tables in a single query. No additional queries are executed when `getMany()` or `getOne()` are called on the related objects that are already loaded from the $graph. Graphs are a useful alternative to xPDO joins.

## Debugging

You can't use the traditional "prepare" and "toSQL" methods:

``` php
$criteria['modResource.id:IN'] = array(1,2,3);
$criteria['TemplateVarResources.tmplvarid'] = 5;
$criteria = $modx->newQuery('modResource', $criteria);
$criteria->prepare();
print $criteria->toSQL();
$pages = $modx->getCollectionGraph('modResource', '{"TemplateVarResources":{"TemplateVar":{}}}', $criteria);
```

The `$criteria` object contains no JOIN instruction: it only names columns from `modResource` and `TemplateVarResources`. SQL printed with `toSQL()` will not execute.

`getCollectionGraph()` adds the join to related tables when it runs, so SQL printed earlier is not accurate.

## See Also

- [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
- [xPDO.getCollectionGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollectiongraph "xPDO.getCollectionGraph")
- [xPDO.getIterator](extending-modx/xpdo/class-reference/xpdo/xpdo.getiterator "xPDO.getIterator")
- [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
- [xPDO](extending-modx/xpdo "xPDO")
