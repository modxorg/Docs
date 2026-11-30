---
title: "xPDOQuery.prepare"
description: "Подготавливает запрос к выполнению."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.prepare"
---

## xPDOQuery::prepare

Собирает SQL-строку и возвращает `PDOStatement` или `null`, если подготовить запрос не удалось. Возвращаемое значение — не объект запроса, его нельзя использовать для цепочки вызовов. Вызывайте перед `toSQL()`, чтобы увидеть SQL до выполнения запроса.

## Синтаксис

```php
PDOStatement|null prepare ([array $bindings = array()], [boolean $byValue = true], [boolean|integer $cacheFlag = null])
```

## Пример

```php
$query = $xpdo->newQuery('Box');
$query->where(array('width:>' => 10));
$query->prepare();
echo $query->toSQL();
```

## Смотрите также

-   [xPDOCriteria.toSQL](extending-modx/xpdo/class-reference/xpdocriteria/xpdocriteria.tosql "xPDOCriteria.toSQL")
-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")