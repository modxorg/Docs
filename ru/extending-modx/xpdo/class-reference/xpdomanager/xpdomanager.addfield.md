---
title: "xPDOManager.addField"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.addfield"
---

## xPDOManager::addField

Добавляет столбец в таблицу класса.

- `dbtype`, `precision`, `phptype` и `null` берутся из схемы класса через `getFieldMeta()`.
- Из `$options` используются только `first` и `after` — они задают положение столбца.

## Синтаксис

```php
boolean addField (string $class, string $name, [array $options = array()])
```

## Пример

```php
$manager = $xpdo->getManager();
$manager->addField('MyVendor\\MyPackage\\MyModel', 'subtitle', array('after' => 'name'));
```

## Смотрите также

-   [alterField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.alterfield "alterField")
-   [removeField](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removefield "removeField")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
