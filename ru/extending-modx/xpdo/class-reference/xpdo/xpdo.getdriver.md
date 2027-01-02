---
title: "xPDO.getDriver"
description: "Получает объект текущего драйвера базы данных."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getdriver"
---

## xPDO::getDriver

Возвращает объект `xPDO\Om\xPDODriver`, который использует экземпляр xPDO. Чтобы узнать имя драйвера (например, `mysql`), прочитайте `$xpdo->getOption('dbtype')`.

## Синтаксис

``` php
xPDO\Om\xPDODriver|null getDriver ()
```

## Пример

``` php
$driver = $xpdo->getDriver();
```

## Смотрите также

-   [xPDO.getConnection](extending-modx/xpdo/class-reference/xpdo/xpdo.getconnection "xPDO.getConnection")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")