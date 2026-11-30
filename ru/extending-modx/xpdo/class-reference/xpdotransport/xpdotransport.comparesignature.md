---
title: "xPDOTransport.compareSignature"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.comparesignature"
---

## xPDOTransport::compareSignature

Сравнивает две сигнатуры пакетов. Если имена пакетов совпадают, возвращает результат `version_compare()`: `-1`, `0` или `1`. Если имена различаются, возвращает `false`.

## Синтаксис

```php
integer|false compareSignature (string $signature1, string $signature2)
```

## Пример


```php
$result = xPDOTransport::compareSignature('my_package-1.0.0-pl', 'my_package-1.0.0-beta');
```

## Смотрите также

-   [xPDOTransport.parseSignature](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.parsesignature "xPDOTransport.parseSignature")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")
