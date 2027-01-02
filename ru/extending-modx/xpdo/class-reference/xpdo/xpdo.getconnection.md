---
title: "xPDO.getConnection"
description: "Получает соединение из пула соединений."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getconnection"
---

## xPDO::getConnection

Возвращает текущее соединение с базой данных, выбирая его из пула, если настроена опция `xPDO::OPT_CONNECTIONS`. Возвращает экземпляр `xPDOConnection` или `null`, если соединение недоступно. Объект `PDO` доступен через свойство соединения `->pdo`.

## Синтаксис

``` php
xPDOConnection|null getConnection ([array $options = array()])
```

## Пример

``` php
$connection = $xpdo->getConnection();
if ($connection) {
    $pdo = $connection->pdo;
}
```

## Смотрите также

-   [xPDO.addConnection](extending-modx/xpdo/class-reference/xpdo/xpdo.addconnection "xPDO.addConnection")
-   [xPDO.connect](extending-modx/xpdo/class-reference/xpdo/xpdo.connect "xPDO.connect")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")