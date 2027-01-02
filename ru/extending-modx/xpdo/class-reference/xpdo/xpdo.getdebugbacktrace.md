---
title: "xPDO.getDebugBacktrace"
description: "Возвращает трассировку текущего стека вызовов."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.getdebugbacktrace"
---

## xPDO::getDebugBacktrace

Возвращает трассировку текущего стека вызовов. Журналирование xPDO не вызывает этот метод и получает трассировку напрямую через `debug_backtrace()` там, где это нужно.

## Синтаксис

```php
array getDebugBacktrace ()
```

## Пример

```php
$trace = $xpdo->getDebugBacktrace();
```

## Смотрите также

-   [xPDO.getDebug](extending-modx/xpdo/class-reference/xpdo/xpdo.getdebug "xPDO.getDebug")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")