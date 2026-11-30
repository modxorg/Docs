---
title: "xPDO.errorCode"
description: "Возвращает код ошибки SQLSTATE последней операции."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.errorcode"
---

## xPDO::errorCode

Возвращает код ошибки SQLSTATE последней операции с базой данных, как он определён в спецификации PDO:

- `null` — ошибок не было;
- `false` — не удалось установить соединение с базой данных.


## Синтаксис

```php
string|null|false errorCode ()
```

## Пример

```php
$code = $xpdo->errorCode();
```

## Смотрите также

-   [xPDO.errorInfo](extending-modx/xpdo/class-reference/xpdo/xpdo.errorinfo "xPDO.errorInfo")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")