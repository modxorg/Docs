---
title: "xPDOManager.addConstraint"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.addconstraint"
---

## xPDOManager::addConstraint

Добавляет ограничение внешнего ключа к таблице класса.

> [!WARNING]
> В xPDO 3.2.0 этот метод — пустая заглушка с TODO в драйверах mysql, pgsql и sqlite и возвращает `null` даже при наличии соединения на запись. Ключи `foreign`, `local` и `constraint` в `$options` не читаются; описывайте ограничение в схеме модели.

## Синтаксис

``` php
boolean addConstraint (string $class, string $name, [array $options = array()])
```

## Пример

``` php
$manager = $xpdo->getManager();
$manager->addConstraint('MyVendor\\MyPackage\\MyModel', 'owner_fk', array(
    'foreign' => 'id',
    'local' => 'owner_id',
    'constraint' => 'Owner',
));
```

## Смотрите также

-   [removeConstraint](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removeconstraint "removeConstraint")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")