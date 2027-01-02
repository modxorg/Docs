---
title: "xPDOQuery.andCondition"
description: "Добавьте условие AND в предложение WHERE."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.andcondition"
---

## xPDOQuery::andCondition

Добавляет условие `AND` в `WHERE`.

## Синтаксис

```php
xPDOQuery andCondition ( $conditions, [ $binding = null], [ $group = 0])
```

## Пример

Получите коробки шириной 12 и высотой 4.

```php
$query = $xpdo->newQuery('Box');
$query->where(array('width' => 12));
$query->andCondition(array('height' => 4));
$boxes = $xpdo->getCollection('Box',$query);
```

**Предупреждение**
Порядок вызовов важен: `andCondition()` вызывайте после `where()`.

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
