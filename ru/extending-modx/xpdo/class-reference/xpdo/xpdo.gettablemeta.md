---
title: "xPDO.getTableMeta"
description: "Возвращает метаданные таблицы для класса."
translation: "extending-modx/xpdo/class-reference/xpdo/xpdo.gettablemeta"
---

## xPDO::getTableMeta

Возвращает «сырую» запись `tableMeta` из карты класса (или класса-предка), например `['engine' => 'InnoDB']`.

В записи нет:

- имени таблицы — оно лежит в `map['table']`;
- префикса пакета — он берётся из карты пакета и `xPDO::OPT_TABLE_PREFIX`.

## Синтаксис

```php
array|null getTableMeta (string $className)
```

## Пример

```php
$meta = $xpdo->getTableMeta('modResource');
```

## Смотрите также

-   [xPDO.getTableClass](extending-modx/xpdo/class-reference/xpdo/xpdo.gettableclass "xPDO.getTableClass")
-   [xPDO.getFieldMeta](extending-modx/xpdo/class-reference/xpdo/xpdo.getfieldmeta "xPDO.getFieldMeta")
-   [xPDO](extending-modx/xpdo/class-reference/xpdo "xPDO")
