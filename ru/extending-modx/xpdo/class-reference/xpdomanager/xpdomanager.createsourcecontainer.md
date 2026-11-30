---
title: "xPDOManager.createSourceContainer"
description: "Создает физический контейнер данных, представленный источником данных."
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createsourcecontainer"
---

## xPDOManager::createSourceContainer()

Создаёт физический контейнер данных, представленный источником данных. Аргумент `$dsnArray` — это массив параметров соединения, полученный из строки DSN через `xPDO::parseDSN()`, а не сама строка DSN.

## Синтаксис

```php
boolean createSourceContainer (
   $dsnArray = null,
   [$username = null],
   [$password = null],
   [$containerOptions = array()]
)
```

## Примеры

Создание базы данных под названием 'MyDatabase'.

```php
$newDatabaseName = 'MyDatabase';
$dsn = 'mysql:host=localhost;dbname='.$newDatabaseName.';charset=utf8';
$manager = $xpdo->getManager();
$manager->createSourceContainer(xPDO::parseDSN($dsn),'myusername','mypassword');
```
