---
title: "xPDO.quote"
description: "Экранирует строку для использования в SQL-операторе."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.quote"
---

## xPDO::quote

Экранирует строку для SQL по правилам текущего драйвера. Отдавайте предпочтение подготовленным запросам со связанными параметрами; этот метод нужен только для сырого SQL.

## Синтаксис

```php
string|integer|boolean quote (string $string, [integer $parameter_type = PDO::PARAM_STR])
```

-   `$string` — значение, которое нужно экранировать.
-   `$parameter_type` — тип параметра PDO: по умолчанию `PDO::PARAM_STR`, для целых чисел — `PDO::PARAM_INT`. С `PDO::PARAM_INT` метод возвращает `integer`; `false` возвращается только если нет соединения с базой данных.

## Пример

```php
$username = $xpdo->quote($username);
$sql = "SELECT * FROM users WHERE username = $username";
```


## Смотрите также

-   [xPDO.escape](extending-modx/xpdo/class-reference/xpdo/xpdo.escape "xPDO.escape")
-   [xPDO.literal](extending-modx/xpdo/class-reference/xpdo/xpdo.literal "xPDO.literal")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
