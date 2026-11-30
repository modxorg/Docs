---
title: "xPDO.removeObject"
description: "Удаляет объект из базы данных."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.removeobject"
---

## xPDO::removeObject

Строит `DELETE`-запрос для класса `$className` и удаляет запись только тогда, когда критериям соответствует ровно одна запись. Экземпляр объекта не создаётся. Возвращает `true` при успехе и `false` при неудаче. После успешного удаления вызывается опция `callback_on_remove`, если она является вызываемой.

## Синтаксис

``` php
boolean removeObject (string $className, mixed $criteria)
```

## Пример

``` php
$xpdo->removeObject('modResource', 42);
```

## Смотрите также

-   [xPDO.removeCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.removecollection "xPDO.removeCollection")
-   [xPDOObject.remove](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/remove "xPDOObject.remove")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
