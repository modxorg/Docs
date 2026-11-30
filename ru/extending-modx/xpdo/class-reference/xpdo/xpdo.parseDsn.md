---
title: "xPDO.parseDSN"
description: "Разбирает строку DSN на составляющие части."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.parseDsn"
---

## xPDO::parseDSN

Возвращает ассоциативный массив с ключами `dbtype`, `host`, `dbname` и `charset`. Передавайте его в методы xPDO, например `xPDOManager::createSourceContainer()`, — они принимают разобранный массив, а не исходную строку DSN.

## Синтаксис

``` php
array parseDSN (string $string)
```

## Пример

``` php
$dsn = 'mysql:host=localhost;dbname=mydb;charset=utf8';
$parts = xPDO::parseDSN($dsn);
// array('dbtype' => 'mysql', 'host' => 'localhost',
//       'dbname' => 'mydb', 'charset' => 'utf8')
```

## Смотрите также

-   [xPDOManager.createSourceContainer](extending-modx/xpdo/class-reference/xpdomanager/xpdomanager.createsourcecontainer "xPDOManager.createSourceContainer")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")