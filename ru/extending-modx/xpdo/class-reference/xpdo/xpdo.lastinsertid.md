---
title: "xPDO.lastInsertId"
description: "Получает ID последней вставленной строки."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.lastinsertid"
---

## xPDO::lastInsertId

Возвращает ID последней строки, вставленной текущим соединением, или `false`, если соединения нет. Метод не принимает аргументов.

## Синтаксис

``` php
string|boolean lastInsertId ()
```

## Пример

``` php
$id = $xpdo->lastInsertId();
```

## Смотрите также

-   [xPDOObject.save](extending-modx/xpdo/class-reference/xpdoobject/persistence-methods/save "xPDOObject.save")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
