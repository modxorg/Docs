---
title: "xPDO.getObjectGraph"
description: "Retrieves a single object instance and related objects defined by a graph, by the specified criteria."
_old_id: "1246"
_old_uri: "2.x/class-reference/xpdo/xpdo.getobjectgraph"
---

## xPDO::getObjectGraph

Retrieves one object instance and the related objects described by a graph.

- `$graph` — an array or a JSON object describing relations from `$className`.
- Criteria — a primary key value, an array of primary key values for objects with multiple primary keys, or an `xPDOCriteria` object.
- Returns `null` if the class is not found or no object matches the criteria.

**Hot Models**
You need the object's data model to use `getObjectGraph`: keep the XML schema with its objects and relations at hand. Joining an object without a defined relation makes the method fail.

## Syntax

``` php
xPDOObject|null getObjectGraph (string $className, array|str $graph, [xPDOCriteria|array|str|int $criteria = null], [bool|int $cacheFlag = true])
```

## Example using Template Variables

### Example of what NOT to do

Do not use `getObjectGraph` to read MODX Template Variable (TV) values:

``` php
// DO NOT DO THIS!!!  TV's have some special methods
$page = $modx->getObjectGraph('modResource', '{"TemplateVarResources":{}}',123);
$output = '';
foreach ($page->TemplateVarResources as $tv) {
    $output .= $tv->get('value');  // or do something else with this value
}
return $output;
```

**Heads Up!**
One object can be joined to a _collection_ of related objects, even though you requested a single object.

Reading TV values this way sometimes yields unusable JSON-encoded values. Do not rely on `getObjectGraph` for Template Variable values unless they are simple text or integers **and** no TV uses its default value. Default TV values are stored elsewhere in the database, so use the `getTVValue` helper instead.

### Use the getTVValue Helper Function

Use `getTVValue` and `setTVValue`:

``` php
$page = $modx->getObject('modResource', 123);
return $page->getTVValue('my_tv_name');
// or (faster)
return $page->getTVValue($tvId); // (ID of the TV)
```

## Example

Get a Box object with ID 134, along with related BoxColors and Color instances already loaded.

``` php
$box = $xpdo->getObjectGraph('Box', array('BoxColors' => array('Color' => array())), 134);
foreach ($box->getMany('BoxColors') as $boxColor) {
    echo $boxColor->getOne('Color')->get('name');
}
```

The same example using a JSON-format $graph parameter.

``` php
$box = $xpdo->getObjectGraph('Box', '{"BoxColors":{"Color":{}}}', 134);
foreach ($box->getMany('BoxColors') as $boxColor) {
    echo $boxColor->getOne('Color')->get('name');
}
```

**No additional queries**
`getObjectGraph` fetches data from related tables in one query. Once an object is loaded from `$graph`, `getMany()` and `getOne()` on it run no extra queries.

## See Also

- [Retrieving Objects](extending-modx/xpdo/retrieving-objects "Retrieving Objects")
- [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
- [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
- [xPDO.getCollectionGraph](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollectiongraph "xPDO.getCollectionGraph")
- [xPDO.getIterator](extending-modx/xpdo/class-reference/xpdo/xpdo.getiterator "xPDO.getIterator")
- [xPDOObject::load](extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/load "xPDOObject::load")
- [xPDO](extending-modx/xpdo "xPDO")
