---
title: "xPDOManager.removeSourceContainer"
description: "Удаляет физический контейнер данных, если он существует."
translation: "extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.removesourcecontainer"
---

## xPDOManager::removeSourceContainer()

Удаляет физический контейнер данных, если он существует. Аргумент `$dsnArray` — массив параметров соединения, полученный из строки DSN через `xPDO::parseDSN()`.

## Синтаксис

```php
boolean removeSourceContainer ($dsnArray = null, $username = null, $password = null)
```

## Примеры

Удаление базы данных под названием 'MyDatabase'.

```php
$newDatabaseName = 'MyDatabase';
$dsn = 'mysql:host=localhost;dbname='.$newDatabaseName.';charset=utf8';
$manager = $xpdo->getManager();
$manager->removeSourceContainer(xPDO::parseDSN($dsn),'myusername','mypassword');
```
