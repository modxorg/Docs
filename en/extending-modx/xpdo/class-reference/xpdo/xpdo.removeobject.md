---
title: "xPDO.removeObject"
description: "Remove an object from the database."
_old_id: "1821"
_old_uri: "2.x/class-reference/xpdo/xpdo.removeobject"
---

## xPDO::removeObject

Builds a `DELETE` query for `$className` and removes a row only when exactly one record matches the criteria. No object instance is created. Returns `true` on success, `false` on failure. After a successful removal, calls the `callback_on_remove` option if it is callable.

## Syntax

``` php
boolean removeObject (string $className, mixed $criteria)
```

## Example

``` php
$xpdo->removeObject('modResource', 42);
```

## See Also

- [xPDO.removeCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.removecollection "xPDO.removeCollection")
- [xPDOObject.remove](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove "xPDOObject.remove")
- [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
