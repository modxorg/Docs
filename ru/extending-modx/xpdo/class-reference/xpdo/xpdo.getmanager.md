---
title: "xPDO.getManager"
description: "Получает класс менеджера для этого соединения xPDO."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getmanager"
---

## xPDO::getManager

Получает класс менеджера для этого соединения xPDO.

Класс `Manager` может выполнять операции, которые не нужно загружать часто:

- создание и изменение табличных структур;
- создание контейнеров данных;
- создание пользовательских классов персистентности;
- другие расширенные операции.

## Синтаксис

```php
xPDO\Om\xPDOManager|null getManager ()
```

## Пример

```php
$manager = $xpdo->getManager();
```

## Смотрите также

-   [xPDOManager](extending-modx/xpdo/class-reference/xpdomanager "xPDOManager")
-   [xPDO](extending-modx/xpdo "xPDO")
