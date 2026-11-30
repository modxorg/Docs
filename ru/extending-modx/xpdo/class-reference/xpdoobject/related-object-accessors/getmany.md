---
title: "getMany"
description: "Получает коллекцию объектов, связанных агрегатными или составными отношениями."
translation: "extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getmany"
---

## xPDOObject::getMany()

Получает коллекцию объектов, связанных агрегатными или составными отношениями.

## Синтаксис

```php
array getMany (
   string $alias,
   [mixed $criteria = null],
   [boolean|integer $cacheFlag = true]
)
```

## Пример

Получить все чанки в категории и вывести их имена.

```php
$category = $xpdo->getObject('SampleCategory',1);
$chunks = $category->getMany('SampleChunk');
foreach ($chunks as $chunk) {
   echo $chunk->get('name').'<br />';
}
```

## Смотрите также

-   [getOne](extending-modx/xpdo/class-reference/xpdoobject/related-object-accessors/getone "getOne")
-   [Работа со связанными объектами](extending-modx/xpdo/retrieving-objects/related-objects "Working with Related Objects")
