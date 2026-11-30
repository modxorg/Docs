---
title: "xPDOTransport.parseSignature"
translation: "extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.parsesignature"
---

## xPDOTransport::parseSignature

Разбирает сигнатуру пакета на два элемента: имя и версию. Дефисы перед числовой версией входят в имя, суффикс релиза (например, `pl`) остаётся в версии. MODX выделяет релиз отдельно.

## Синтаксис

```php
array parseSignature (string $signature)
```

## Пример

```php
$parts = xPDOTransport::parseSignature('my_vendor-my_package-1.0.0-pl');
// ['my_vendor-my_package', '1.0.0-pl']
```

## Смотрите также

-   [xPDOTransport.compareSignature](extending-modx/xpdo/class-reference/xpdotransport/xpdotransport.comparesignature "xPDOTransport.compareSignature")
-   [xPDOTransport](extending-modx/xpdo/class-reference/xpdotransport "xPDOTransport")