---
title: "xPDOQuery.orCondition"
description: "Добавьте условие OR в оператор WHERE в запросе."
translation: "extending-modx/xpdo/class-reference/xpdoquery/xpdoquery.orcondition"
---

## xPDOQuery::orCondition

Добавляет условие `OR` в `WHERE`.

## Синтаксис

```php
xPDOQuery orCondition ( $conditions, [ $binding = null], [ $group = 0])
```

## Пример

Получите коробки шириной 12 или 14.

```php
$query = $xpdo->newQuery('Box');
$query->where(array(
   'width' => 14,
));
$query->orCondition(array(
   'width' => 12,
));
$boxes = $xpdo->getCollection('Box',$query);
```

### Предупреждение

Порядок вызовов важен: `orCondition()` вызывайте после `where()`.

## Другой пример

Альтернативный синтаксис для `OR` — префикс `OR` в ключе массива, переданного `where()`. По умолчанию условия в массиве объединяются через `AND`.

Страница опубликована (`published = 1`), `pub_date` равен нулю или не позже текущего времени, `unpub_date` равен нулю или позже текущего времени.

```php
$criteria = $modx->newQuery('modResource');
$criteria->where(array(
    'published' => 1,
        array(
            'pub_date' => 0,
            'OR:pub_date:<=' => time(),
        ),
        array(
            'unpub_date' => 0,
            'OR:unpub_date:>' => time(),
        ),
    )
);
```

## Пример с объединёнными таблицами

Фильтр может ссылаться на поля других таблиц.

```php
$query = $modx->newQuery('modUser');
$query->innerJoin('modUserProfile','Profile');
$query->where(array(
   'modUser.username' => $email,
));
$query->orCondition(array(
   'Profile.email' => $email,
));
$user = $modx->getObject('modUser', $query);
```

В ключе можно использовать имя класса (`modUser`) или псевдоним (`Profile`).

## Смотрите также

-   [xPDOQuery](extending-modx/xpdo/class-reference/xpdoquery "xPDOQuery")
