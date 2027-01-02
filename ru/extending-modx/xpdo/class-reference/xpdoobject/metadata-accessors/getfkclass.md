---
title: "getFKClass"
description: "Получить имя класса, связанного внешним ключом с указанным ключом поля."
translation: "extending-modx/xpdo/class-reference/xpdoobject/metadata-accessors/getfkclass"
---

## xPDOObject::getFKClass()

Возвращает класс, связанный внешним ключом с полем `$k`. Используется для отношения «один к одному» с текущим объектом.

## Синтаксис

```php
string|false|null getFKClass (string $k)
```

## Примеры

Получите имя класса, связанного с полем 'book' объекта 'myChapter':

```php
$chapter = $xpdo->getObject('myChapter',12);
echo $chapter->getFKClass('book');
// prints "myBook"
```
