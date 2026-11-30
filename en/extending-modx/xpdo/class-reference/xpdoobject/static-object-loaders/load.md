---
title: "load"
description: "This function is responsible for loading a single object instance from a row in the database table represented by a specific class"
_old_id: "1191"
_old_uri: "2.x/class-reference/xpdoobject/static-object-loaders/load"
---

## xPDOObject::load()

Loads one object instance from a **row** of the class's database table.

In MODX, `modAccessibleObject` overrides this method: it checks the `load` policy and returns `null` when access is denied.

## Syntax

``` php
static object|null load(
   xPDO &$xpdo,
   string $className,
   mixed $criteria,
   [boolean|integer $cacheFlag = true]
)
```

