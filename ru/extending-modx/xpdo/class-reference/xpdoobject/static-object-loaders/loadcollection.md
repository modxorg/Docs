---
title: "loadCollection"
description: "Эта функция отвечает за загрузку коллекции экземпляров объектов из строк в таблице базы данных, представленной определенным классом."
translation: "extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/loadcollection"
---

## xPDOObject::loadCollection()

Загружает коллекцию экземпляров объектов из **строк** таблицы соответствующего класса.

В MODX `modAccessibleObject` переопределяет этот метод: он загружает экземпляры через `_loadInstance()`, который проверяет политику `load` и пропускает объекты, которые пользователю нельзя загрузить.

## Синтаксис

```php
static array loadCollection(
    xPDO &$xpdo,
    string $className,
    [mixed $criteria = null],
    [boolean|integer $cacheFlag = true]
)
```

