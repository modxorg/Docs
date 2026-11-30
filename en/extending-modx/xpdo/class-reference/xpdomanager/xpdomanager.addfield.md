---
title: "xPDOManager.addField"
_old_id: "1891"
_old_uri: "2.x/class-reference/xpdomanager/xpdomanager.addfield"
---

## xPDOManager::addField

Adds a column to a class's table.

- `dbtype`, `precision`, `phptype` and `null` come from the class schema via `getFieldMeta()`.
- Of `$options`, only `first` and `after` are used, to position the column.

## Syntax

``` php
boolean addField (string $class, string $name, [array $options = array()])
```

## Example

``` php
$manager = $xpdo->getManager();
$manager->addField('MyVendor\\MyPackage\\MyModel', 'subtitle', array('after' => 'name'));
```

## See Also

- [alterField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.alterfield "alterField")
- [removeField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removefield "removeField")
- [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
