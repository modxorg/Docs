---
title: "xPDOManager.addIndex"
_old_id: "1894"
_old_uri: "2.x/class-reference/xpdomanager/xpdomanager.addindex"
---

## xPDOManager::addIndex

Adds an index to a class's table.

- The definition (`columns`, `type`, `unique`) is looked up by name in the class metadata via `getIndexMeta()`.
- Passing `columns` or `unique` in `$options` has no effect.

## Syntax

``` php
boolean addIndex (string $class, string $name, [array $options = array()])
```

## Example

``` php
$manager = $xpdo->getManager();
$manager->addIndex('MyVendor\\MyPackage\\MyModel', 'name_idx');
```

## See Also

- [removeIndex](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removeindex "removeIndex")
- [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
