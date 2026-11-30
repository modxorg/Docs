---
title: "xPDOManager.alterObjectContainer"
_old_id: "1890"
_old_uri: "2.x/class-reference/xpdomanager/xpdomanager.alterobjectcontainer"
---

## xPDOManager::alterObjectContainer

Alters an existing object container (table) to match the current schema of the class.

> [!WARNING]
> In xPDO 3.2.0 this method is an empty TODO stub in the mysql, pgsql and sqlite drivers. The usual advice to call it after changing a field, index or constraint does not work; apply schema changes to the table manually.

## Syntax

``` php
boolean alterObjectContainer (string $className, [array $options = array()])
```

## Example

``` php
$manager = $xpdo->getManager();
$manager->alterObjectContainer('MyVendor\\MyPackage\\MyModel');
```

## See Also

- [createObjectContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createobjectcontainer "createObjectContainer")
- [removeObjectContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removeobjectcontainer "removeObjectContainer")
- [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")