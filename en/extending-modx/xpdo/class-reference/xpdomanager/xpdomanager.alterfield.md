---
title: "xPDOManager.alterField"
_old_id: "1892"
_old_uri: "2.x/class-reference/xpdomanager/xpdomanager.alterfield"
---

## xPDOManager::alterField

Alters an existing column of a class's table.

- `dbtype`, `precision`, `phptype` and `null` come from the class schema via `getFieldMeta()` and pass to `getColumnDef()`.
- Of `$options`, only `first` and `after` are used.

## Syntax

``` php
boolean alterField (string $class, string $name, [array $options = array()])
```

## Example

``` php
$manager = $xpdo->getManager();
$manager->alterField('MyVendor\\MyPackage\\MyModel', 'subtitle', array('first' => true));
```

## See Also

- [addField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.addfield "addField")
- [removeField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removefield "removeField")
- [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
