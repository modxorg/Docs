---
title: "xPDOManager.alterField"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.alterfield"
---

## xPDOManager::alterField

Изменяет существующий столбец в таблице класса.

- `dbtype`, `precision`, `phptype` и `null` берутся из схемы класса через `getFieldMeta()` и передаются в `getColumnDef()`.
- Из `$options` используются только `first` и `after`.

## Синтаксис

``` php
boolean alterField (string $class, string $name, [array $options = array()])
```

## Пример

``` php
$manager = $xpdo->getManager();
$manager->alterField('MyVendor\\MyPackage\\MyModel', 'subtitle', array('first' => true));
```

## Смотрите также

-   [addField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.addfield "addField")
-   [removeField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removefield "removeField")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
