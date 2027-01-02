---
title: "xPDOManager.createObjectContainer"
description: "Создает контейнер для постоянного объекта данных."
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createobjectcontainer"
---

## xPDOManager::createObjectContainer()

Создаёт контейнер объектов (таблицу) для постоянного объекта данных.

- Контейнер объектов — это таблица; контейнер источника — источник данных (база данных), который создаёт `createSourceContainer()`.
- Имя таблицы берётся из схемы. Связанные таблицы **не создаются**.

## Синтаксис

```php
boolean createObjectContainer (string $className)
```

## Примеры

```php
$manager = $xpdo->getManager();
$manager->createObjectContainer('Person');
```

В сниппете MODX используйте `$modx` и сначала добавьте пакет вместе с классами модели:

```php
$modx->addPackage('yourpkg',MODX_CORE_PATH.'components/yourpkg/model/','prefix_');
$manager = $modx->getManager();
$manager->createObjectContainer('Myobject');
```

Префикс базы данных не зависит от префикса MODX: `modx_` для MODX и `mypkg_` для таблиц пакета.
