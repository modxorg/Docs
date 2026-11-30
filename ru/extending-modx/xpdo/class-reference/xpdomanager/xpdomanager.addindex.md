---
title: "xPDOManager.addIndex"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.addindex"
---

## xPDOManager::addIndex

Добавляет индекс в таблицу класса.

- Определение индекса (`columns`, `type`, `unique`) ищется по имени в метаданных класса через `getIndexMeta()`.
- Передача `columns` или `unique` в `$options` ни на что не влияет.

## Синтаксис

```php
boolean addIndex (string $class, string $name, [array $options = array()])
```

## Пример

```php
$manager = $xpdo->getManager();
$manager->addIndex('MyVendor\\MyPackage\\MyModel', 'name_idx');
```

## Смотрите также

-   [removeIndex](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removeindex "removeIndex")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
