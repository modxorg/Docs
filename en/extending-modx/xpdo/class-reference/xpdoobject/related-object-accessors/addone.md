---
title: "addOne"
description: "Adds an object related to this instance by a foreign key relationship."
_old_id: "1145"
_old_uri: "2.x/class-reference/xpdoobject/related-object-accessors/addone"
---

## xPDOObject::addOne()

Adds an object related to this instance through a foreign key.

## Syntax

``` php
boolean addOne (
   mixed &$obj,
   [string $alias = '']
)
```

## Example

Add a Rank to a newly-created Person, then save both through cascading.

``` php
$person = $xpdo->newObject('Person',1);
$person->set('fname','Johnny');
$person->set('lname','Benjamins');
$rank = $xpdo->newObject('Rank');
$rank->set('title','CEO');
$rank->set('level',1);
$person->addOne($rank);
$person->save(); // will save both person and rank
```

## Troubleshooting

If the call fails, raise the logging level:

``` php
$modx->setLogLevel(4); // show all debugging info
```

If you get this error:

``` php
Foreign key definition for class , alias XXXXX not found, or cardinality is not 'one'.
```

- You may need [addMany()](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany) instead.
- In the XML schema for the class calling `addOne()`, check that the relation to the object you add has `cardinality="one"`.

## See Also

- [Working with Related Objects](extending-modx/xpdo/retrieving-objects/related-objects "Working with Related Objects")
- [addMany()](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/addmany)
