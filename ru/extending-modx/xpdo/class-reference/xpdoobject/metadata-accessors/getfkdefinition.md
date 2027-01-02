---
title: "getFKDefinition"
description: "Получить определение внешнего ключа для псевдонима отношения из схемы."
translation: "extending-modx/xpdo/class-reference/xpdoobject/metadata-accessors/getfkdefinition"
---

## xPDOObject::getFKDefinition()

Возвращает определение внешнего ключа для псевдонима отношения из схемы. Используется для поиска классов в отношении «один ко многим» с текущим объектом.

## Синтаксис

```php
array|null getFKDefinition (string $alias)
```

## Примеры

Получить определение FK пользователя, который только что отредактировал документ.

```php
$document = $modx->getObject('modResource',1);
$fkdef = $document->getFKDefinition('EditedBy');
print_r($fkdef);

/* Outputs:
Array (
  [class] => MODX\Revolution\modUser
  [local] => editedby
  [foreign] => id
  [cardinality] => one
  [owner] => foreign
  [type] => aggregate
) */
```
