---
title: "_loadRows"
description: "Загружает набор результатов из базы данных и возвращает объект `PDOStatement` с этим набором."
translation: "extending-modx/xpdo/class-reference/xpdoobject/static-object-loaders/loadrows"
---

## xPDOObject::\_loadRows()

Эта функция отвечает за загрузку набора результатов из базы данных и возврат объекта `PDOStatement`, представляющего набор результатов.

## Синтаксис

```php
static PDOStatement|null _loadRows(
   &$xpdo,
   string $className,
   mixed $criteria
)
```

