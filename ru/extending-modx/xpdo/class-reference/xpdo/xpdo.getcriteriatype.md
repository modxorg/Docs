---
title: "xPDO.getCriteriaType"
description: "Возвращает тип объекта критериев."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteriatype"
---

## xPDO::getCriteriaType

Возвращает тип переданного значения критериев:

- имя PHP-типа для скаляров (`integer`, `string`, `array` и так далее);
- `xPDOCriteria` или `xPDOQuery` для соответствующих объектов;
- `null`, если объект не является корректными критериями.

## Синтаксис

```php
string|null getCriteriaType (mixed $criteria)
```

## Пример

```php
$type = $xpdo->getCriteriaType(42);
// 'integer'

$type = $xpdo->getCriteriaType(array('name' => 'John'));
// 'array'

$criteria = $xpdo->newQuery('modResource');
$type = $xpdo->getCriteriaType($criteria);
// 'xPDOQuery'
```

## Смотрите также

-   [xPDO.getCriteria](extending-modx/xpdo/class-reference/xpdo/xpdo.getcriteria "xPDO.getCriteria")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")