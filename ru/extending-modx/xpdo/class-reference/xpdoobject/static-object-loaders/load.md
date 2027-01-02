---
title: "load"
description: "Эта функция отвечает за загрузку одного экземпляра объекта из строки в таблице базы данных, представленной определенным классом."
translation: "extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/load"
---

## xPDOObject::load()

Загружает один экземпляр объекта из **строки** таблицы соответствующего класса.

В MODX `modAccessibleObject` переопределяет этот метод: он проверяет политику `load` и возвращает `null`, если доступ запрещён.

## Синтаксис

```php
static object|null load(
   xPDO &$xpdo,
   string $className,
   mixed $criteria,
   [boolean|integer $cacheFlag = true]
)
```

