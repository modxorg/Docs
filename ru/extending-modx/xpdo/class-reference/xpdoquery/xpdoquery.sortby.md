---
title: "xPDOQuery.sortby"
description: "Добавьте в запрос предложение ORDER BY."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.sortby"
---

## xPDOQuery::sortby

Добавляет в запрос `ORDER BY`.

## Синтаксис

```php
xPDOQuery sortby (string|xPDOExpression $column, [string $direction = 'ASC'])
```

## Пример

Получите объекты `Box`, отсортированные по имени.

```php
$query = $xpdo->newQuery('Box');
$query->sortby('name','ASC');
$boxes = $xpdo->getCollection('Box',$query);
```

Случайный порядок задаёт `RAND()`:

```php
$query = $xpdo->newQuery('Box');
$query->sortby('RAND()');
$boxes = $xpdo->getCollection('Box',$query);
```

Метод принимает и функции базы данных. `FIELD()` задаёт собственный порядок результатов:

```php
$query = $xpdo->newQuery('modResource');
$query->sortby('FIELD(modResource.id, 4,7,2,5,1 )');
$boxes = $xpdo->getCollection('modResource',$query);
```

Сырой фрагмент SQL оберните в [xPDOExpression](extending-modx/xpdo/class-reference/xpdoexpression "xPDOExpression"): тогда он не будет принят за имя столбца.

```php
$query = $xpdo->newQuery('modResource');
$query->sortby($xpdo->expression('COUNT(*)'), 'DESC');
```

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
