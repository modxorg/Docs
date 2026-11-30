---
title: "xPDO.addDerivativeCriteria"
description: "Добавляет условие по class_key, фильтрующее производные классы по ключу класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.addderivativecriteria"
---

## xPDO::addDerivativeCriteria

Добавляет условие `class_key` в критерии для классов с одиночным наследованием по таблице.

Когда родительский класс помечен как `inherit="single"`, его производные классы хранятся в той же таблице и различаются по `class_key`. Этот метод гарантирует, что запросы к родительскому классу возвращают только строки запрошенного класса.

## Синтаксис

``` php
xPDO\Om\xPDOQuery addDerivativeCriteria (string $className, xPDO\Om\xPDOQuery $criteria)
```

Если `$criteria` не является `xPDOQuery`, он возвращается без изменений, и фильтры не добавляются.

## Пример

``` php
$criteria = $xpdo->newQuery('modResource', array('parent' => 12));
$criteria = $xpdo->addDerivativeCriteria('modResource', $criteria);
$resources = $xpdo->getCollection('modResource', $criteria);
```

## Смотрите также

-   [xPDO.newQuery](extending-modx/xpdo/class-reference/xpdo/xpdo.newquery "xPDO.newQuery")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")