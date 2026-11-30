---
title: "xPDO.literal"
description: "Обрезает кавычки и символы экранирования в строке."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.literal"
---

## xPDO::literal

Обрезает кавычки и символы экранирования по краям строки, чтобы подставить её в сырой SQL уже без кавычек — как идентификатор или литерал. Метод **не экранирует** и не заключает значение в кавычки. Поэтому его нельзя использовать для очистки пользовательского ввода: по возможности применяйте подготовленные запросы со связанными параметрами.

## Синтаксис

```php
string literal (string $string)
```

## Пример

```php
$tableName = $xpdo->literal($xpdo->getTableName('Box'));
$sql = 'SELECT * FROM ' . $tableName;
```

## Смотрите также

-   [xPDO.escape](extending-modx/xpdo/class-reference/xpdo/xpdo.escape "xPDO.escape")
-   [xPDO.quote](extending-modx/xpdo/class-reference/xpdo/xpdo.quote "xPDO.quote")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
