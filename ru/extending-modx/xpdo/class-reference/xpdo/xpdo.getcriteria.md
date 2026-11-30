---
title: "xPDO.getCriteria"
description: "Создаёт объект xPDOQuery для класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteria"
---

## xPDO::getCriteria

Создаёт `xPDO\Om\xPDOQuery`, вызывая `newQuery($className, $type, $cacheFlag)`. Если `$type` — не объект, критерии считаются условием и уходят в `where()`; поиска предопределённых определений `'object'` и `'collection'` не происходит.

## Синтаксис

``` php
xPDO\Om\xPDOQuery getCriteria (string $className, [string $type = null], [boolean|integer $cacheFlag = true])
```

## Пример

``` php
$criteria = $xpdo->getCriteria('modResource', array('published' => 1));
```

## Смотрите также

-   [xPDO.getCriteriaType](extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteriatype "xPDO.getCriteriaType")
-   [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")