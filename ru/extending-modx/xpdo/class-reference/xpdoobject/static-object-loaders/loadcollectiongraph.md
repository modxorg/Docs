---
title: "loadCollectionGraph"
description: "Эта функция отвечает за загрузку коллекции экземпляров объектов, а также связанных экземпляров объектов, указанных в «графе» класса, из таблиц,…"
translation: "extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/loadcollectiongraph"
---

## xPDOObject::loadCollectionGraph()

Загружает коллекцию экземпляров объектов и связанные экземпляры, указанные в «графе» класса, из таблиц набора связанных классов.

Если `$graph` передан строкой, `bindGraph()` разбирает её как JSON. Иначе передайте массив:

- ключ — псевдоним связи;
- значение для связи без вложенных связей — пустой массив, чтобы связь была распознана.

## Синтаксис

```php
static array loadCollectionGraph(xPDO &$xpdo, string $className, string|array $graph, mixed $criteria, boolean|integer $cacheFlag)
```

