---
title: "xPDO.getTableName"
description: "Получает фактическое имя таблицы времени выполнения из указанного имени класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.gettablename"
---

## xPDO::getTableName

Возвращает фактическое имя таблицы времени выполнения для указанного имени класса. Если определить таблицу не удалось, возвращается `null`.

## Синтаксис

```php
string|null getTableName (string $className, [boolean $includeDb = false])
```

## Пример

```php
echo $xpdo->getTableName('Box');
```

## Смотрите также

-   [xPDO](extending-modx/xpdo "xPDO")
