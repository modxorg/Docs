---
title: "getFieldName"
description: "Получает имя поля, представленное в контейнере базы данных."
translation: "extending-modx/xpdo/class-reference/xpdoobject/metadata-accessors/getfieldname"
---

## xPDOObject::getFieldName()

Возвращает имя поля, как оно представлено в базе данных: с указанием таблицы объекта или псевдонима `$alias` и заключённое в кавычки.

## Синтаксис

```php
string|null getFieldName (string $k, [string $alias = null])
```

## Примеры

```php
$document = $modx->getObject('modResource',1);
echo $document->getFieldName('editedby');
// prints `site_content`.`editedby`
```
