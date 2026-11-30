---
title: "xPDO.getCount"
description: "Извлекает количество xPDOObjects по указанному массиву или xPDOCriteria."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getcount"
---

## xPDO::getCount

Извлекает количество `xPDOObjects` по указанному массиву или `xPDOCriteria`.

Если вы указываете `select()`, запустите запрос напрямую. `getCount()` автоматически заменяет `select()`.

По умолчанию `getCount()` использует `COUNT(DISTINCT primaryKeyField)` на основе определения первичного ключа указанного класса. Если в запросе есть `GROUP BY` или `HAVING`, он оборачивает запрос в `SELECT COUNT(*) FROM (SELECT 1 AS _c ...) cq`, и подсчитываются уже сгруппированные строки.

### Синтаксис

```php
integer getCount (string $className, [mixed $criteria = null])
```

## Пример

Получить количество объектов Box с шириной 20.

```php
$total = $xpdo->getCount('Box',array(
   'width' => 20,
));
```

Если передать объект запроса вторым параметром, критерии **limit** могут быть проигнорированы.

```php
$query = $modx->newQuery('States');
$query->limit(10, 0);  // <-- вероятно, вы хотите поставить эту строку ПОСЛЕ getCount

$total_states = $modx->getCount('States',$query);

// Если у вас 50 штатов, это может вывести 50, а не 10! Быть осторожен!
$modx->log(modX::LOG_LEVEL_ERROR, "Total States: $total_states");
```

## Смотрите также

-   [xPDO.getObject](extending-modx/xpdo/class-reference/xpdo/xpdo.getobject "xPDO.getObject")
-   [xPDO.getCollection](extending-modx/xpdo/class-reference/xpdo/xpdo.getcollection "xPDO.getCollection")
-   [xPDO](extending-modx/xpdo "xPDO")
