---
title: "xPDO.setLogLevel"
description: "Устанавливает состояние уровня ведения журнала для экземпляра XPDO."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.setloglevel"
---

## xPDO::setLogLevel

## Синтаксис

```php
integer setLogLevel ([integer $level = xPDO::LOG_LEVEL_FATAL])
```

Возвращает предыдущий уровень журнала.

## Пример

```php
$xpdo->setLogLevel(xPDO::LOG_LEVEL_INFO);
```

## Смотрите также

-   [xPDO](extending-modx/xpdo "xPDO")
