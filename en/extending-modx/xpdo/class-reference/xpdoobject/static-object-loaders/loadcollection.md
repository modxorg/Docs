---
title: "loadCollection"
description: "This function is responsible for loading a collection of object instances from rows in the database table represented by a specific class."
_old_id: "1192"
_old_uri: "2.x/class-reference/xpdoobject/static-object-loaders/loadcollection"
---

## xPDOObject::loadCollection()

Loads a collection of object instances from **rows** of the class's database table.

In MODX, `modAccessibleObject` overrides this method: it loads instances through `_loadInstance()`, which checks the `load` policy and skips objects the user cannot load.

## Syntax

``` php
static array loadCollection(
    xPDO &$xpdo,
    string $className,
    [mixed $criteria = null],
    [boolean|integer $cacheFlag = true]
)
```

