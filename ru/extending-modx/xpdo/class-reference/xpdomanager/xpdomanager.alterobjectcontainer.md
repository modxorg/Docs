---
title: "xPDOManager.alterObjectContainer"
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.alterobjectcontainer"
---

## xPDOManager::alterObjectContainer

Изменяет существующий контейнер объектов (таблицу) в соответствии с текущей схемой класса.

> [!WARNING]
> В xPDO 3.2.0 этот метод — пустая заглушка с TODO в драйверах mysql, pgsql и sqlite. Рекомендация вызывать его после изменения поля, индекса или ограничения сейчас не работает: изменения схемы придётся применять к таблице вручную.

## Синтаксис

``` php
boolean alterObjectContainer (string $className, [array $options = array()])
```

## Пример

``` php
$manager = $xpdo->getManager();
$manager->alterObjectContainer('MyVendor\\MyPackage\\MyModel');
```

## Смотрите также

-   [createObjectContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createobjectcontainer "createObjectContainer")
-   [removeObjectContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removeobjectcontainer "removeObjectContainer")
-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")